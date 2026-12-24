# Cloudflare Tunnel & Domain Routing

Route `saladimu.my.id` and its subdomains securely through Cloudflare Tunnel (`cloudflared`) with no open router ports.

## 1. Install `cloudflared`

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /etc/apt/keyrings/cloudflare-main.gpg >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt update && sudo apt install -y cloudflared
cloudflared --version
```

## 2. Authenticate & Create Tunnel

```bash
cloudflared tunnel login
cloudflared tunnel create rasp-server
```

## 3. Configure `~/.cloudflared/config.yml`

Replace `<YOUR_TUNNEL_ID>` with your tunnel UUID.

```yaml
tunnel: <YOUR_TUNNEL_ID>
credentials-file: /home/pi/.cloudflared/<YOUR_TUNNEL_ID>.json

ingress:
  # Home Server Dashboard (FastAPI/Docker)
  - hostname: saladimu.my.id
    service: http://localhost:8000

  # Glance Dashboard
  - hostname: dash.saladimu.my.id
    service: http://localhost:8085

  # File Browser
  - hostname: files.saladimu.my.id
    service: http://localhost:8080

  # SSH (if configured)
  - hostname: ssh.saladimu.my.id
    service: ssh://localhost:22

  # DeepSeek Harness on instabox-rasp2 (via SSH tunnel on Port 3080)
  - hostname: dsh.saladimu.my.id
    service: http://127.0.0.1:3080
    originRequest:
      httpHostHeader: 127.0.0.1:3080

  - service: http_status:404
```

## 4. Route DNS & Sync Service Config

```bash
sudo cp /home/pi/.cloudflared/config.yml /etc/cloudflared/config.yml
cloudflared tunnel route dns rasp-server saladimu.my.id
cloudflared tunnel route dns rasp-server dash.saladimu.my.id
cloudflared tunnel route dns rasp-server files.saladimu.my.id
cloudflared tunnel route dns rasp-server dsh.saladimu.my.id
sudo systemctl restart cloudflared
sudo systemctl status cloudflared --no-pager
```

## Ingress Summary

| Hostname | Local Target | Service |
| --- | --- | --- |
| `https://saladimu.my.id` | `http://localhost:8000` | Home Server Dashboard |
| `https://dash.saladimu.my.id` | `http://localhost:8085` | Glance Dashboard |
| `https://files.saladimu.my.id` | `http://localhost:8080` | File Browser |
| `https://dsh.saladimu.my.id` | `http://127.0.0.1:3080` | DeepSeek Harness (via tunnel) |
