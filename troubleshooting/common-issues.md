# Common Issues & Resolutions

## 1. `sqlite3`: `attempt to write a readonly database (8)`
- **Cause:** `data/dashboard.db` is owned by `root:root` (`-rw-r--r--`).
- **Fix:** Stop the container and run `sqlite3` with `sudo`.

## 2. `umount: /mnt/usb: target is busy`
- **Cause:** Running `filebrowser` container holds a bind mount reference to `/mnt/usb`.
- **Fix:** `docker stop filebrowser && sudo umount /mnt/usb`

## 3. File Browser shows empty `usb-files`
- **Cause:** Container started before `/dev/sda1` was mounted at `/mnt/usb`.
- **Fix:** Mount first (`sudo mount /mnt/usb`), then `docker restart filebrowser`.

## 4. Old `sal1` or `files` folders visible in File Browser
- **Fix:** Move needed files out of `/mnt/usb/sal1`, remove empty directory, or remove `- /home/pi/files:/srv/files` from `~/filebrowser/docker-compose.yml` if only USB should be visible.

## 5. `dsh.saladimu.my.id` returns `403 Forbidden` / blank dark screen
- **Fix:** Start `dsh` with `--public-url https://dsh.saladimu.my.id --trusted-host dsh.saladimu.my.id`. Check browser Console and `curl -I http://127.0.0.1:3080/assets/index-*.js` if errors persist.

## 6. Docker build DNS failure (`Temporary failure resolving 'deb.debian.org'`)
- **Fix:** Verify host connectivity (`ping -c 2 8.8.8.8 && ping -c 2 deb.debian.org`). If Docker fails DNS, add `"dns": ["8.8.8.8", "1.1.1.1"]` to `/etc/docker/daemon.json`, restart Docker, and rebuild with `docker compose build --no-cache --progress=plain`.

## 7. Glance ignores `glance.yml` (v0.7.0+)
- **Fix:** Mount to `/app/config/glance.yml` instead of `/app/glance.yml`.

## 8. Homarr shows `(unhealthy)` right after start
- **Cause:** Initial SQLite setup takes 1–2 minutes.
- **Fix:** Wait ~30–60s and check `docker ps` and `curl -I http://localhost:7575`.

## 9. `/etc/dphys-swapfile` opens blank
- **Fix:** Check `/swapfile` or install `sudo apt install -y dphys-swapfile`.
