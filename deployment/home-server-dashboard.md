# Home Server Dashboard (`Saladimu/rasp`)

Deployed at `/home/pi/homeserver` using Docker Compose (`home-server-dashboard` on port `8000`).

## Initial Setup

```bash
cd /home/pi
mv rasp-* homeserver
cd /home/pi/homeserver
cp .env.example .env
nano .env
docker compose up -d --build
```

## Verify & Seed

```bash
docker ps | grep home-server-dashboard
# Optional database seed:
docker exec -it home-server-dashboard python /app/backend/seed.py
```

## Updating After OpenHands / Git Pushes

```bash
cd /home/pi/homeserver && git pull origin main && docker compose up -d --build
```

## Useful Docker Commands

| Action | Command |
| --- | --- |
| View logs | `docker compose logs -f` |
| Restart | `docker compose restart` |
| Stop | `docker compose down` |
| Rebuild | `docker compose up -d --build` |
