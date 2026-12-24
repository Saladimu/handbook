# GitHub MCP Server & OpenHands Configuration

## GitHub MCP Server (via `STDIO`)

In the **Add Server** modal:

- **Server Type:** `STDIO`
- **Name:** `github`
- **Command:** `npx`
- **Arguments (one per line):**
  - `-y`
  - `@modelcontextprotocol/server-github`
- **Environment Variables:**
  - `GITHUB_PERSONAL_ACCESS_TOKEN=<YOUR_GITHUB_PAT>`

Scope the fine-grained PAT strictly to `Saladimu/rasp` with minimal permissions (`Contents: Read-only`, plus `Issues` / `Pull Requests` only if needed).

## OpenHands Model Routing via FreeLLMAPI

- Endpoint: `http://<YOUR_PI_IP>:3001/v1` or `https://llm.saladimu.my.id/v1`
- Custom Model: `openai/qwen3.8-flash` (requests `qwen3.8-flash` specifically; FreeLLMAPI still controls upstream provider fallback/retry)
- To let OpenHands pick dynamically from the pool, use `openai/auto`.
