# Reminders & Telegram User Mappings Spec

OpenHands prompt specification for `Saladimu/rasp` (`/admin`):

- **Telegram User Mappings:** Add **Edit** alongside **Delete** on each row so admins can update `@username` and numeric `chat_id` in place.
- **Reminders Dropdown:** Add a `<select>` dropdown in Reminders create/edit forms populated from saved Telegram user mappings (showing `@username (chat_id)`), keeping existing manual/unmapped `chat_id` handling intact.
- **Sync & Auth:** Preserve admin session auth, `X-CSRF-Token` validation, and `ALERT_TIMEZONE` / `Asia/Jakarta` scheduling.
- **Verification:** `python3 -m py_compile backend/main.py` and rebuild via `cd /home/pi/homeserver && git pull origin main && docker compose up -d --build`.
