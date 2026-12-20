- Boot USB → connect wifi via iwctl
	- `station wlan0 scan && station wlan0 connect HU-Student`
Then mount root, boot, then swap.
- `mount /dev/nvme0n1p3 /mnt`
- `mount /dev/nvme0n1p1 /mnt/boot`
- `swapon /dev
	- OR
	- `mount /dev/sdb2 /mnt`
	- `mount` (`--mkdir` if `/boot` isn't there) `/dev/sdb1 /mnt/boot`
	- 
- `arch-chroot /mnt`
- `pacman -S linux linux-firmware linux-headers`
- `grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB --removable`
- `grub-mkconfig -o /boot/grub/grub.cfg`
- `mkinitcpio -P`

- `exit`
- `reboot`
