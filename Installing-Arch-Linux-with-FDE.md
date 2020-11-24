## Prepare installation

- see also the [official guide](https://wiki.archlinux.org/index.php/Installation_guide#Pre-installation) until `Partition the disks`
- `ls /sys/firmware/efi/efivars`
- plug lan cable in
- `ping archlinux.org`
- `timedatectl set-ntp true`

## Setup disks

### ESP

- plug USB drive in
- create 1G ESP on USB drive
  - `fdisk /dev/<usb>`
  - delete all partitions: `d`
  - use gpt: `g`
  - create 1G EFI partition: `n` `<enter>` `<enter>` `+1G` `t` `1`
  - persist changes: `w`
- create filesystem: `mkfs.fat -F32 /dev/<usb>1`
- if ESP already existed: copy contents from old ESP to new ESP, delete old ESP
- `/dev/<usb>1` is now referred to as `/dev/<esp>`

### Encrypted container (LUKS 1)

- check whether GRUB supports LUKS 2 (checked in 2020/11)
- create luks1 container:
  - `gdisk /dev/<luks disk>`
  - create partition: `n` `<enter>` `<enter>` `+<size>G` `<enter>`
  - persist changes: `w`
- create container: `cryptsetup luksFormat --type luks1 /dev/<luks partition>`
- open container: `cryptsetup open /dev/<luks partition> cryptlvm`
- create physical volume (LVM): `pvcreate /dev/mapper/cryptlvm`
- create volume group (LVM): `vgcreate arch /dev/mapper/cryptlvm
- optional more logical volumes: `lvcreate -L <size>G arch -n <label>`
- use rest of the space for root partition: `lvcreate -l 100%FREE arch -n root`
- create filesystems for all logical volumes:
  - `mkfs.ext4 /dev/arch/<label>`

## Installation

- see also the [official guide](https://wiki.archlinux.org/index.php/Installation_guide#Installation)
- mount root filesystem: `mount /dev/arch/root /mnt`
- create directory for ESP: `mkdir /mnt/efi`
- install arch: `pacstrap /mnt base linux linux-firmware base-devel vim man-db man-pages texinfo lvm2 grub efibootmgr`
- for all partitions that should automatically be mounted during boot:
  - create directories where they should be mounted
  - mount them
- create fstab: `genfstab -U /mnt >> /mnt/etc/fstab`
- mount ESP: `mount /dev/<esp> /mnt/efi`
- chroot into your new installation: `arch-chroot /mnt`

## Configure the system

- see also the [official guide](https://wiki.archlinux.org/index.php/Installation_guide#Configure_the_system) until `Initramfs`

### Localization

- timezone: `ln -sf /usr/share/zoneinfo/Europe/Berlin /etc/localtime`
- hardware clock: `hwclock --systohc`
- edit `/etc/locale.gen`:
  - uncomment `en_US.UTF-8 UTF-8`
- generate locales: `locale-gen`
- set `LANG` variable: `echo "LANG=en_US.UTF-8" > /etc/locale.conf`
- use NTP: `timedatectl set-ntp true`

### Networking

- set hostname: `echo "<hostname>" > /etc/hostname`
- edit `/etc/hosts` and add the following lines:
  - `127.0.0.1	localhost <hostname>`
  - `::1	localhost <hostname>`
- install network manager of choice (NetworkManager is only example)
  - install NetworkManager: `pacman -S networkmanager`
  - enable NetworkManager: `systemctl enable NetworkManager.service`

## Configure Booting

### Initramfs

- edit `/etc/mkinitcpio.conf`:
  - add `encrypt` and `lvm2` in `HOOKS` after `block` and `keyboard` and before `fsck`
- generate initramfs: `mkinitcpio -P`

### Bootloader

- find out UUID of partition of `cryptlvm` with `blkid`
- edit `/etc/default/grub` and change the following lines:
  - `GRUB_ENABLE_CRYPTODISK=y`
  - `GRUB_CMDLINE_LINUX="... cryptdevice=UUID=<UUID>:cryptlvm root=/dev/arch/root ..."`
- install Grub on ESP: `grub-install --removable --target=x86_64-efi --efi-directory=/efi --bootloader-id=grub --boot-directory=/efi --recheck`
- generate grub config: `grub-mkconfig -o /efi/grub/grub.cfg`
- configure uefi using `efibootmgr`:
  - use `\\` as separators in paths
  - create: `efibootmgr --create --disk <esp> --part <esp> --loader <path to .efi> --label <label>`
  - delete: `efibootmgr -b <hex> -B`
  - order: `efibootmgr -o <hex1>,<hex2>, ...`
  - verbose: `efibootmgr -v`

### Prepare reboot

- set root password: `passwd`
- leave chroot: `exit`
- unmount all partitions: `umount -R /mnt`
- shutdown: `poweroff`
- remove installation media
- start computer

### Swap / Hibernation

- create file: `dd if=/dev/zero of=/swapfile bs=1M count=24576 status=progress`
- set permissions: `chmod 600 /swapfile`
- convert file to swapfile: `mkswap /swapfile`
- activate swap: `swapon /swapfile`
- append to `/etc/fstab`:
  - `/swapfile none swap sw 0 0`
- edit `/etc/mkinitcpio.conf`:
  - add `resume` in `HOOKS` after `lvm2`
- regenerate initramfs: `mkinitcpio -P`
- determine resume offset:
  - `filefrag -v /swapfile`
  - first entry of physical offset in row ext 0
- edit `/etc/default/grub` and change the following line:
  - `GRUB_CMDLINE_LINUX="... resume=/dev/arch/root resume_offset=<offset> ..."`
- regenerate grub config: `grub-mkconfig -o /efi/grub/grub.cfg`

### Avoid having to enter password twice

- create keyfile: `dd bs=512 count=4 if=/dev/random of=/root/cryptlvm.keyfile iflag=fullblock`
- set permissions: `chmod 000 /root/cryptlvm.keyfile`
- add key to LUKS: `cryptsetup -v luksAddKey /dev/<luks partition> /root/cryptlvm.keyfile`
- edit `/etc/mkinitcpio.conf` and change the following line:
  - `FILES=(/root/cryptlvm.keyfile)`
- regenerate initramfs: `mkinitcpio -P`
- edit `/etc/default/grub` and change the following line:
  - `GRUB_CMDLINE_LINUX="... cryptkey=rootfs:/root/cryptlvm.keyfile ..."`
- regenerate grub config: `grub-mkconfig -o /efi/grub/grub.cfg`

## After installation

### User management

- install basic tools: `pacman -S zsh git openssh wget`
- add user: `useradd -m -G wheel -s /bin/zsh <username>`
- change password: `passwd <username>`
- enable sudo with `EDITOR=vim visudo`:
  - uncomment `%wheel ALL=(ALL) ALL`
- logout from root and continue as user

### [AUR](https://github.com/Jguer/yay)

- `mkdir .cloned`
- `cd .cloned`
- `git clone https://aur.archlinux.org/yay.git`
- `cd yay`
- `makepkg -si`

### Config files

Most of my config files in the home directory are in my github dotfiles repository.
A list of all other config files that I edited is in `./other_configs`.

- get ssh keys to new machine
- `git clone --bare git@github.com:felixauringer/dotfiles.git $HOME/.dotfiles`
- `git --git-dir=$HOME/.dotfiles --work-tree=$HOME checkout`

### Setup shell and Icons

- install [Oh My Zsh](https://ohmyz.sh/#install) with `sh -c "$(wget https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh -O -)"`
- move to correct installation directory: `mv ~/.oh-my-zsh ~/.cloned/oh-my-zsh`
- install [powerlevel10k](https://github.com/romkatv/powerlevel10k#oh-my-zsh) theme: `git clone --depth=1 https://github.com/romkatv/powerlevel10k.git $HOME/.cloned/oh-my-zsh/custom/themes/powerlevel10k`
- install font: `yay -S ttf-meslo-nerd-font-powerlevel10k`
- download [Arc icon theme](https://github.com/horst3180/arc-icon-theme#installation): `git clone https://github.com/horst3180/arc-icon-theme --depth 1 $HOME/.cloned`
- move icons to expected location: `mkdir -p $HOME/.icons && cp -r $HOME/.cloned/arc-icon-theme/Arc $HOME/.icons`
