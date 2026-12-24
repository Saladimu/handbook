# Bluetooth OBEX Object Push Receiver

Auto-accept incoming Bluetooth file transfers directly into `/home/pi/files`.

## 1. Confirm `obexd` Path

```bash
which obexd || ls /usr/libexec/bluetooth/obexd
```

## 2. Create `obex-push.service`

```bash
sudo tee /etc/systemd/system/obex-push.service > /dev/null <<'EOF'
[Unit]
Description=Bluetooth OBEX Object Push Receiver
After=bluetooth.service
Requires=bluetooth.service

[Service]
User=pi
Group=pi
ExecStart=/usr/libexec/bluetooth/obexd -n -a -r /home/pi/files
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
```

## 3. Enable, Start & Verify

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now obex-push
sudo systemctl is-active obex-push
sdptool browse local | grep -i "Object Push"
```

## 4. Test from Phone

1. Unpair and re-pair `rasp` on your phone so it refreshes Bluetooth profiles.
2. Share a small test image via **Bluetooth** to `rasp`.
3. Verify it appears in `/home/pi/files` or File Browser.
