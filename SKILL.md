---
name: managed-agents-setup
description: Zero-to-production Anthropic Managed Agents + Routines setup. Takes a non-technical business owner from "I have an Anthropic account" to a running cloud agent with scheduled tasks, vault-backed MCP credentials, kill switch and cost monitor — without typing a command. Auto-invoke on phrases like "set up Anthropic agents", "deploy a Claude agent", "build me a managed agent", "create a routine", "schedule a Claude task", "make Claude check X every morning", "I want a cloud agent that runs by itself". Pairs with /ai-ops-architect (orchestrator picks the preset) and the optional sibling /n8n (workflow runtime).
---

# Managed Agents Setup

> This kit references a sibling `/n8n` skill that may not be present on every install. If `/n8n` is missing, the routing in the decision matrix simply skips the n8n branch — the rest of the kit works standalone.

> Pairs with `/ai-ops-architect` (orchestrator) + `/n8n` (workflow runtime, optional). The orchestrator decides what to build; this skill builds the agent.

## When to use

- User has an Anthropic API key and wants a cloud-hosted agent on a schedule
- Workshop attendee picked an agent preset from `/ai-ops-architect` and is ready to deploy
- Need a Routine (scheduled `claude.ai/code/routines` job) instead of a workflow
- Stateful, conversational, or long-running task with vault-backed MCP credentials

## When NOT to use

- User wants a 2-SaaS webhook flow with no reasoning → `/n8n`
- User wants a sub-hourly cron with bash → server-cron on AWS (or Routine if no server)
- Pure research / strategy questions with no build intent
- Audit / discovery (no preset chosen yet) → `/ai-ops-architect` first

## Phases

The skill walks Phase 0 → 7 in sequence with confirmation between each. Phase detail lives in `references/phases/<n>-*.md` so this file stays scannable.

| # | Phase | Script / output |
|---|---|---|
| 0 | Pre-flight | `bash scripts/preflight.sh` → JSON status |
| 1 | Anthropic Console | Workspace + API key (Playwright or manual paste) |
| 2 | Local CLI + SDK | `bash scripts/install-cli.sh` |
| 3 | Vault seeding | `python3 scripts/vault-seeder.py` + `bash scripts/mcp-bridge.sh` |
| 4 | First environment | `bash scripts/create-environment.sh primary` |
| 5 | Create the agent | `bash scripts/create-agent.sh <preset-id>` (presets in `references/business-outcome-presets.json`) |
| 6 | Schedule via Routine | `bash scripts/create-routine.sh <agent-id> <cron>` |
| 7 | Handoff | `bash scripts/smoke-test.sh` + 1-pager + kill switch + daily cost monitor |

## Quick start

```bash
bash ~/.claude/skills/managed-agents-setup/scripts/preflight.sh         # Phase 0
bash ~/.claude/skills/managed-agents-setup/scripts/install-cli.sh       # Phase 2
python3 ~/.claude/skills/managed-agents-setup/scripts/vault-seeder.py \
  --secrets-env ~/agents-cc/shared/secrets.env --vault-name primary     # Phase 3
bash ~/.claude/skills/managed-agents-setup/scripts/create-environment.sh primary
bash ~/.claude/skills/managed-agents-setup/scripts/create-agent.sh trades-quote-triage
bash ~/.claude/skills/managed-agents-setup/scripts/create-routine.sh "$(cat ~/.claude/managed-agents/agents/trades-quote-triage.txt)" "0 9 * * *"
bash ~/.claude/skills/managed-agents-setup/scripts/smoke-test.sh
bash ~/.claude/skills/managed-agents-setup/scripts/verify.sh             # 5-AC verifier
```

## Reference index — load on demand

| If user asks about | Load |
|---|---|
| "What's in each phase?" | `references/phases/<n>-*.md` |
| "Which MCP servers does it support?" | `references/mcp-servers-catalog.md` |
| "How does the connector setup decide which path?" | `references/connector-strategy.md` (4-tier) |
| "What presets are available?" | `references/business-outcome-presets.json` (35 presets across 8 verticals) |
| "How are environments configured?" | `references/environment-templates.json` |
| "Which agent template fits my use case?" | `references/agent-templates.json` |
| "How much will this cost?" | `references/cost-calculator.md` |
| "When/how do scheduled triggers fire?" | `references/routines-cron-cheatsheet.md` |
| "Something's broken" | `references/troubleshooting.md` |
| "What's the handoff one-pager look like?" | `references/handoff-template.md` |

## Hard rules

- **NEVER fabricate facts** — agent IDs, vault IDs, cost figures, URLs come from script output, never invented. Sister to ai-ops-architect's rule.
- **NEVER skip kill switch + cost monitor** — both must be wired before declaring "live". `scripts/killswitch.sh` + `scripts/daily-cost-monitor.py` are mandatory in Phase 7.
- **NEVER use n8n for the maintainer's own infra** — boundary rule: this kit's own glue is server cron + agents-cc (not n8n). For user-owned automations n8n is fine; for the kit's internal pipeline, route to server cron + agents-cc. Exception: explicit ask.
- **NEVER ask the user to type a command** — Playwright + Bash do the work; user only approves prompts.
- **NEVER log secrets** — pasted API keys go to vault via `read -s`, never to stdout / transcript / git.
- **Cap at 1-3 agents per session** — quality over volume. Force selection.
- **Verify Anthropic beta header is current** — check `references/phases/5-agent.md` for the live header value before each agent create.

## Decision matrix (collapsed)

```text
client-facing AI? → managed-agent (this skill)
2+ SaaS, webhook, no reasoning? → /n8n
cadence < 1hr + bash? → server cron
cadence ≥ 1hr + reasoning? → Routine (this skill, Phase 6)
stateful conversation? → managed-agent (this skill)
else → server cron / Routine
```

Full version in `~/.claude/skills/ai-ops-architect/references/runtime-decision-matrix.md`.

## Connector strategy (collapsed)

```text
Tier 1: claude.ai passthrough (claude mcp list shows claude_ai_<service>)
Tier 2: Rube (https://rube.app/mcp) — one OAuth → 500+ apps, default for new
Tier 3: Direct MCP (per service in references/mcp-servers-catalog.md)
Tier 4: Manual API key paste (last resort, masked, vault-stored)
```

Full version: `references/connector-strategy.md`.

## Refusal rules

These rules are inlined here so they apply on every install, regardless of which personal memory files the user has. Hard refuse means: do not produce the output, explain why, offer the alternative.

- **"Build me 10 agents"** → refuse bulk. Cap 1-3 per session, force selection.
- **"Use n8n for the kit's own internal infra"** → refuse, route to server-cron + agents-cc. (User-owned n8n workflows are still fine — this rule is about the kit's own glue layer.)
- **"Make a Claude bot for me"** without a stated outcome → refuse. Send to `/ai-ops-architect` for north-star + preset selection.
- **Anything Xero in n8n** → hard refuse, route to server scripts + Xero MCP (Xero's OAuth pattern is hostile to n8n).
- **"Skip the cost monitor"** → refuse. Mandatory in Phase 7.
- **"Skip the kill switch"** → refuse. Mandatory in Phase 7.
- **"Just give me the deploy instructions, I'll run them later"** for monitors / watchdogs / alerters → hard refuse. Deploy live (cron + alerter channel wired in this session) or don't ship. Instructions are not a delivered build.
- **"Hardcode this venue/price/date/name/ID"** without an explicit source → hard refuse. Mark TBC and ask the user. Inference from past context is never confirmation.
- **Marketing copy that promises refunds / money-back / satisfaction guarantees** → hard refuse. Use process language, not outcome guarantees.
- **Marketing copy that promises ongoing support / weekly Q&A / helpdesk** → hard refuse. Use process language, not outcome guarantees.
- **Marketing copy inviting casual drop-ins or free chats** → hard refuse. Every unpaid chat displaces a paid scoping call.
- **Mixing personal finance / banking / tax / bankruptcy with marketing** → hard refuse. Keep those topics in their own channel.

## State

`~/.claude/managed-agents/` (chmod 700) holds:
- `vault-id.txt`, `env-id.txt` — IDs from Phase 3-4
- `agents/<preset-id>.txt` — agent IDs per preset
- `routines/<agent-id>.txt` — routine IDs
- `ship.log` — append-only deploy trail

`~/.claude/skills/managed-agents-setup/.state/` (chmod 700, gitignored):
- `preflight.json` — last preflight result
- `verify.log` — last verify run

## Architecture (high level)

```
User Mac → ant CLI / SDK / API → Anthropic Platform (Workspace + Agent + Env + Vault + Sessions)
                                                ↓ MCP via vault
                                                Third-party MCP (GHL, Stripe, Notion, Rube, ...)

claude.ai Routines → /fire endpoint or cron schedule → fires a Managed Agent session

Optional: AWS server (server-setup) for sub-hourly cron + webhook glue → managed-agents.sh
```

Full architecture diagram: `SKILL.md.full` (the previous version, kept for reference).

## Pairs with

- `/ai-ops-architect` — orchestrator that picks WHICH agent before delegating here
- `/n8n` — workflow sister skill, called when 2+ SaaS + webhook + no reasoning
- `/schedule (Claude Code built-in scheduling command, no skill dir)` — wrapper for the Routines runtime when cadence ≥ 1hr
- `server-setup` — AWS layer for sub-hourly cron + webhook glue (optional)
