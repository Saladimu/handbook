# Handbook

Centralized knowledge repository for Home Server documentation, deployment guides, administration procedures, troubleshooting, and technical references.

## Documentation Structure

- [Getting Started](getting-started/README.md) — Hardware specifications, operating system overview, and setup foundations.
- [Deployment](deployment/README.md) — Cloudflare Tunnel, Docker stacks, File Browser, Glance, DeepSeek Harness, and Telegram bot setup.
- [Admin Guides](admin-guides/README.md) — USB mounting, database maintenance, backups, Bluetooth OBEX, and dashboard specifications.
- [Developer Guides](developer-guides/README.md) — GitHub MCP server setup, OpenHands configuration, and Git workflow.
- [Troubleshooting](troubleshooting/README.md) — Common issues, root causes, and fixes.
- [Technical Reference](technical-reference/README.md) — Architecture, service/port matrix, network notes, and stack references.

## Security

Sensitive values (tokens, tunnel IDs, credentials, and SSH keys) must be represented by placeholders such as `<YOUR_TUNNEL_ID>`, `<YOUR_TELEGRAM_TOKEN>`, `<YOUR_GITHUB_PAT>`, and `<YOUR_DSH_TOKEN>`.

Store real secrets in a password manager or protected environment files such as `.env` files excluded by `.gitignore`. Never commit credentials, private keys, or access tokens.
