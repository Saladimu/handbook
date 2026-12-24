# USB Drive Mounting & Unmounting (`SAL1`)

## 1. Identify Drive

```bash
lsblk -f
```

Example output: `/dev/sda1` (`vfat` / FAT32, label `SAL1`, UUID `<SAL1_UUID>`).

## 2. Mount with Read/Write Permissions

```bash
sudo mkdir -p /mnt/usb
sudo mount -t vfat -o uid=1000,gid=1000 /dev/sda1 /mnt/usb
df -h /mnt/usb && ls -lh /mnt/usb
```

## 3. Safe Unmount (with File Browser Running)

Stop File Browser before unmounting to avoid `target is busy`:

```bash
docker stop filebrowser && sudo umount /mnt/usb && docker start filebrowser
```

When re-plugging `SAL1`:

```bash
sudo mount /mnt/usb && docker restart filebrowser
```

## 4. Mounting a Different or Second USB Drive

- **Swapping one at a time on `/mnt/usb`:**
  - FAT32/exFAT/NTFS: `sudo mount -o uid=1000,gid=1000 /dev/sda1 /mnt/usb`
  - ext4: `sudo mount /dev/sda1 /mnt/usb`
- **Second drive alongside `SAL1`:**
  - `sudo mkdir -p /mnt/usb2`
  - `sudo mount -o uid=1000,gid=1000 /dev/sdb1 /mnt/usb2`
  - Optional `/etc/fstab` entry:
    ```text
    UUID=<NEW_DRIVE_UUID>  /mnt/usb2  auto  defaults,nofail,x-systemd.device-timeout=5,uid=1000,gid=1000,umask=022  0  0
    ```
