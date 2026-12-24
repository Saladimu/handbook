# Architecture, Ports & Network Reference

## Service & Port Matrix

| Service | Host | Port | Subdomain / Access |
| --- | --- | --- | --- |
| Home Server Dashboard | `rasp` | `8000` | `https://saladimu.my.id` |
| File Browser | `rasp` | `8080` | `https://files.saladimu.my.id` |
| Glance Dashboard | `rasp` | `8085` | `https://dash.saladimu.my.id` |
| FreeLLMAPI | `rasp` | `3001` | Local / `https://llm.saladimu.my.id/v1` |
| ngrok UI | `rasp` | `4040` | Local |
| DeepSeek Harness (`dsh`) | `instabox-rasp2` | `3080` | `https://dsh.saladimu.my.id` (via SSH tunnel) |
| Glance Dashboard | `instabox-rasp2` | `8085` | `http://172.16.0.2:8085` (local to `rasp2`) |

## Network Isolation Note (`instabox-rasp2`)

- `instabox-rasp2` uses `eth0` (`172.16.0.2/30`, gateway `172.16.0.1`).
- Without Tailscale active, there is no direct route between `instabox-rasp2` and `rasp` (`192.168.1.155`). Use SSH tunnels, File Browser downloads/uploads, or physical USB transfer as bridges.

## Recommended Lightweight Additions (1 GB RAM Friendly)

| Service | Purpose | Host Port | Est. RAM |
| --- | --- | --- | --- |
| Syncthing | Auto-sync phone/PC folders to `/home/pi/files` | `8384` | ~40 MB |
| Homarr | Alternative dashboard portal | `7575` | ~30 MB |
| Uptime Kuma | Telegram alerts on container downtime | `3005` | ~70 MB |
| n8n | Visual workflow automation | `5678` | ~120 MB |
