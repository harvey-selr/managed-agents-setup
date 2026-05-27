# scripts/ — environment variables reference

Most scripts in this directory work standalone — `preflight.sh`, `install-cli.sh`, `vault-seeder.py`, `create-environment.sh`, `create-agent.sh`, `create-routine.sh`, `smoke-test.sh`, `killswitch.sh`, `daily-cost-monitor.py`, `rotate.sh`, `share-log.sh`, etc. They only need `ANTHROPIC_API_KEY`.

A subset of scripts — the **optional server-glue tier** — wire Managed Agents into a user's existing Ubuntu VPS (commonly an AWS EC2 box running `~/agents-cc`). These read the env vars below. If the env vars are unset, the scripts print a friendly skip message and exit 0 — the rest of the kit still works.

## Server-glue env vars

| Variable | Required for | Example | Notes |
|---|---|---|---|
| `MANAGED_AGENTS_SERVER_HOST` | install-server-glue.sh, link-to-server.sh, promote-v2-to-managed-agents.sh, telegram-commands-patch.sh, opt-in preflight remote probe | `13.239.20.39` or `agents.example.com` | IP or hostname of your server. |
| `MANAGED_AGENTS_SERVER_USER` | all of the above | `ubuntu` | SSH user. Defaults to `ubuntu` if unset. |
| `MANAGED_AGENTS_SSH_KEY` | all of the above | `$HOME/.ssh/my-server.pem` | Absolute path to the SSH private key. |
| `MANAGED_AGENTS_TARGET_UNIT` | telegram-commands-patch.sh | `telegram-bot` or `telegram-bot-v2` | systemd user unit name of your existing Telegram bot. Defaults to `telegram-bot`. |
| `MANAGED_AGENTS_WATCH_UNITS` | ec2-agent-health-monitor.sh | `"webhook-server telegram-bot"` | Space-separated systemd user units to probe. Defaults to `webhook-server`. |
| `ANTHROPIC_API_KEY` | install-server-glue.sh, link-to-server.sh, promote-v2-to-managed-agents.sh | `sk-ant-...` | Required for any agent call. |
| `WEBHOOK_PORT` | install-server-glue.sh | `8080` | Default 8080. |
| `WEBHOOK_SECRET` | install-server-glue.sh | (random hex) | Auto-generated if unset. |

## Per-service env vars

| Variable | Used by | Example | Notes |
|---|---|---|---|
| `N8N_INSTANCE_HOST` | vault-seeder.py, rotate.sh | `acme.app.n8n.cloud` | Your n8n cloud subdomain (or self-hosted hostname). If unset, the placeholder `<your-n8n-subdomain>.app.n8n.cloud` lands in the vault and you can update it via the Anthropic console later. |
| `CLIENT_SLUG` | vault-seeder.py (--client flag also works) | `acme-corp` | Optional. Namespaces state into `~/.claude/managed-agents/<slug>/`. |
| `CHECK_SERVER=1` | preflight.sh | `1` | Opt-in remote SSH probe. Also requires `MANAGED_AGENTS_SERVER_HOST` and `MANAGED_AGENTS_SSH_KEY`. |

## Typical setup

Put these in a `.env` file or your shell profile:

```
export ANTHROPIC_API_KEY=sk-ant-...

# Optional: only if you have a VPS you want to wire in
export MANAGED_AGENTS_SERVER_HOST=your.server.com
export MANAGED_AGENTS_SERVER_USER=ubuntu
export MANAGED_AGENTS_SSH_KEY=$HOME/.ssh/your-key.pem

# Optional: only if you have an n8n cloud instance
export N8N_INSTANCE_HOST=yourname.app.n8n.cloud
```

If you don't have a server or n8n, skip the optional vars — the core install (Phases 0–7) does not require them.

## For Claude driving the install

When walking a user through the install:

1. Always start with `ANTHROPIC_API_KEY` and `preflight.sh`.
2. Only mention the server-glue scripts if the user explicitly asks about a VPS or already has `~/agents-cc/` locally.
3. For `vault-seeder.py`, ask which services they actually use — only prompt for `N8N_INSTANCE_HOST` if they say they use n8n.
4. For `mcp-bridge.sh`, treat the per-service entries in `../references/mcp-bridge.json` as templates: prompt the user for any `<your-...>` placeholder (GHL location ID, Supabase project ref, Meta ad account ID, Framer URL) before pushing to vault.
