# Docker Stack: File Browser & Glance

## File Browser (Port `8080`)

### First-Time Database Initialization

Initialize `filebrowser.db` **before** adding the admin user:

```bash
rm -rf filebrowser.db
touch filebrowser.db
docker run --rm -v $(pwd)/filebrowser.db:/database/filebrowser.db filebrowser/filebrowser:latest config init -d /database/filebrowser.db
docker run --rm -v $(pwd)/filebrowser.db:/database/filebrowser.db filebrowser/filebrowser:latest users add admin <YOUR_ADMIN_PASSWORD> --perm.admin -d /database/filebrowser.db
```

### Run with USB Drive (`/mnt/usb`)

```yaml
services:
  filebrowser:
    image: filebrowser/filebrowser:latest
    container_name: filebrowser
    ports:
      - "8080:80"
    volumes:
      - /mnt/usb:/srv/usb:rslave
      - ./filebrowser.db:/database/filebrowser.db
    restart: unless-stopped
```

Start the stack:

```bash
cd ~/filebrowser
docker compose up -d
```

## Glance Dashboard (Port `8085`)

### On `rasp`

Glance v0.7.0+ expects the config file at `/app/config/glance.yml`:

```bash
mkdir -p /home/pi/glance
touch /home/pi/glance/glance.yml

docker rm -f glance
docker run -d \
  --name glance \
  --restart unless-stopped \
  -p 8085:8085 \
  -v /home/pi/glance/glance.yml:/app/config/glance.yml \
  glanceapp/glance:latest
```

### On `instabox-rasp2`

```bash
mkdir -p /data/glance/config && cd /data/glance
cat << 'EOF' > /data/glance/docker-compose.yml
services:
  glance:
    image: glanceapp/glance
    container_name: glance
    restart: unless-stopped
    ports:
      - "8085:8080"
    volumes:
      - ./config:/app/config
      - /etc/localtime:/etc/localtime:ro
EOF
```

Starter `config/glance.yml`:

```yaml
server:
  host: 0.0.0.0
  port: 8080

pages:
  - name: Home
    columns:
      - size: small
        widgets:
          - type: clock
            hour-format: 24h
          - type: server-stats
      - size: full
        widgets:
          - type: bookmarks
            groups:
              - title: Links
                links:
                  - title: Glance Docs
                    url: https://github.com/glanceapp/glance
```

```bash
cd /data/glance && docker compose up -d && docker ps | grep glance
```
