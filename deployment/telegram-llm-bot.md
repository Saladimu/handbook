# Lightweight Telegram AI Bot

A low-footprint Python service (~30 MB RAM) that listens for Telegram messages and routes requests to the local `freellmapi` Docker container (port `3001`).

## Docker Auto-Restart Policy

```bash
docker update --restart unless-stopped filebrowser freellmapi-freellmapi-1
```

## Checking FreeLLMAPI Routing Logs

```bash
docker logs --tail 25 -f freellmapi-freellmapi-1
```
