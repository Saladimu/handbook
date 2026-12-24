# Dashboard Database Maintenance (`dashboard.db`)

## Manual Purge & VACUUM

Because `data/dashboard.db` is owned by `root:root`, run `sqlite3` with `sudo` after stopping the container:

```bash
cd /home/pi/homeserver
docker compose stop dashboard

sudo sqlite3 /home/pi/homeserver/data/dashboard.db \
  "DELETE FROM health_history WHERE datetime(checked_at) < datetime('now', '-3 days');"
sudo sqlite3 /home/pi/homeserver/data/dashboard.db "VACUUM;"
sudo sqlite3 /home/pi/homeserver/data/dashboard.db "PRAGMA integrity_check;"

docker compose up -d
docker ps | grep home-server-dashboard
```

*Note:* Previously reduced `dashboard.db` from **7.2 MB** to **3.1 MB** with `PRAGMA integrity_check` returning `ok`.

## Planned `/admin` Features (OpenHands Spec)

- Live **Total DB Size** and **`health_history` Record Count** readouts
- **Purge `health_history`** (older than `N` days or all rows, optional `VACUUM`)
- **Backup & Restore (`*.gz`)** using SQLite online backup API, gzip compression, staging validation (`SQLite format 3\x00` + `PRAGMA integrity_check`), and pre-restore safety backup
