# Raspberry Pi Home Server Overview

## Hardware & System Specs

- **Board:** Raspberry Pi (1 GB RAM)
- **Storage:** 64 GB MicroSD Card (expanded via `rpi-clone` from 32 GB to ~58.7 GB rootfs)
- **Operating System:** Debian / Raspberry Pi OS (64-bit, Bookworm / Trixie)
- **Networking:** Ethernet/LAN, Tailscale Mesh VPN, Cloudflare Tunnel (`cloudflared`)

## Memory & Swap Configuration (2 GB)

To prevent Out-Of-Memory (OOM) errors on 1 GB RAM when running Docker containers, expand swap space to **2048 MB (2 GB)**.

### Method A: Standard `/swapfile`

```bash
ls -lh /swapfile
sudo swapoff -a
sudo fallocate -l 2G /swapfile || sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

### Method B: `dphys-swapfile`

If `/etc/dphys-swapfile` is blank, install it first:

```bash
sudo apt update && sudo apt install -y dphys-swapfile
sudo nano /etc/dphys-swapfile
```

Set:

```text
CONF_SWAPFILE=/var/swap
CONF_SWAPSIZE=2048
CONF_SWAPFACTOR=2
CONF_MAXSWAP=2048
```

Apply and verify:

```bash
sudo apt remove systemd-zram-generator -y
sudo dphys-swapfile setup
sudo dphys-swapfile swapon
free -h
```

## Cloning SD Card (32 GB to 64 GB)

Using `rpi-clone`:

```bash
cd ~
lsblk
sudo rpi-clone sda
sudo shutdown -h now
```

After swapping the card into the built-in slot and booting:

```bash
df -h /
docker ps
sudo tailscale up --reset   # Only if Tailscale shows offline
```
