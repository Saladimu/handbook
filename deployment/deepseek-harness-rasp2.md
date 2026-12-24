# DeepSeek Harness on `instabox-rasp2`

## Prerequisites

- `/data` with free storage (~16 GB available on `/dev/vdb`)
- Node.js `v24.24.0`, `pnpm 12.15.0`, `git 2.47.3`, `tmux`

## 1. Clone & Install

```bash
cd /data
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
```

## 2. Run in `tmux` (with Trusted Host Flags)

```bash
tmux new -s dsh
cd /data/deepseek-harness
pnpm dsh web --no-open --public-url https://dsh.saladimu.my.id --trusted-host dsh.saladimu.my.id
```

Copy the printed tokenized URL (`https://dsh.saladimu.my.id/?token=<YOUR_DSH_TOKEN>`), then detach with `Ctrl + B`, `D`.

### Handy `tmux` Commands

- Re-attach: `tmux attach -t dsh`
- List sessions: `tmux ls`
- Stop: attach, then `Ctrl + C`

## 3. SSH Tunnel from Chromebook

Because `instabox-rasp2` is on an isolated subnet (`172.16.0.2/30`), forward port `3080`:

```bash
ssh -N -L 3080:127.0.0.1:3080 -p 2222 <INSTABOX_SSH_USER>@ssh.instabox.sh
```

Or run your local helper script `~/dsh-tunnel.sh`.

## 4. ChromeOS Terminal SSH Shortcut

Include `-p 2222` in the Command field:

```text
ssh -p 2222 <INSTABOX_SSH_USER>@ssh.instabox.sh
```

Auto-cd into `/data` on login by adding to `~/.bashrc` on `instabox-rasp2`:

```bash
grep -qxF 'if [ -d /data ] && [ "$PWD" = "$HOME" ]; then cd /data; fi' ~/.bashrc || echo 'if [ -d /data ] && [ "$PWD" = "$HOME" ]; then cd /data; fi' >> ~/.bashrc
```
