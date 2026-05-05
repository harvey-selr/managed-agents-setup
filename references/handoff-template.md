# Handoff template (Phase 7 output)

> The skill ends each session by writing this one-pager. It's the user's reference for what was deployed, how it runs, what it costs, and how to kill it. Append-only at `~/.claude/managed-agents/ship.log` records the same.

```markdown
# Your managed agent — built {{DATE}}

## What's running

| # | Agent | Model | URL / id | Cost (est) | Kill switch |
|---|---|---|---|---|---|
| 1 | {{name_1}} | {{model_1}} | {{agent_id_1}} | {{cost_1}}/mo | `bash scripts/killswitch.sh {{agent_id_1}}` |
| 2 | {{name_2}} | {{model_2}} | {{agent_id_2}} | {{cost_2}}/mo | `bash scripts/killswitch.sh {{agent_id_2}}` |

## Routines (scheduled triggers)

| Agent | Cron | Routine ID | Last fire |
|---|---|---|---|
| {{agent_1}} | {{cron_1}} | {{routine_id_1}} | (none yet) |

## How to use it (today)

- Agent 1: {{first_action_1}}
- Agent 2: {{first_action_2}}

## What to watch for the first week

- {{daily_check_1}}
- {{daily_check_2}}
- Any failure email from `daily-cost-monitor.py` — runs every morning, alerts if any agent crosses {{cost_cap}}/day

## Connectors connected

| Service | Tier | How |
|---|---|---|
{{services_table}}

Vault ID: `{{vault_id}}`  
Environment ID: `{{env_id}}`

## Where things live

- Agent IDs: `~/.claude/managed-agents/agents/<preset>.txt`
- Routine IDs: `~/.claude/managed-agents/routines/<agent-id>.txt`
- Vault ID: `~/.claude/managed-agents/vault-id.txt`
- Env ID: `~/.claude/managed-agents/env-id.txt`
- Per-build secrets: stored in Anthropic Vault (never in plaintext)
- Ship log: `~/.claude/managed-agents/ship.log` (tab-separated, append-only)

## If something breaks

1. Re-run `/managed-agents-setup` — pick "diagnose existing agent"
2. Check the kill switch above to pause the offender without affecting the others:
   - `bash ~/.claude/skills/managed-agents-setup/scripts/killswitch.sh <agent-id>`
3. Check `daily-cost-monitor.py` output for spend anomalies:
   - `python3 ~/.claude/skills/managed-agents-setup/scripts/daily-cost-monitor.py`
4. Worst case: `claude mcp remove <service>` removes a misbehaving connector cleanly

## Cost guardrails (mandatory)

- **Daily cost monitor**: cron'd via `daily-cost-monitor.py`, emails or Telegrams the user if any agent exceeds {{cost_cap}}/day
- **Kill switch**: one bash command pauses an agent without deleting it. Re-enable by removing the pause flag in the Anthropic console
- **Cost cap suggestion**: $5/day starter, scale based on usage; tune in `daily-cost-monitor.py` constants

## Next session

Suggested when you have 30+ minutes:
- {{next_build_1}}
- {{next_build_2}}

Or come back any time and run `/ai-ops-architect` for a fresh audit against your current state, or `/skills-discovery` to see what other skills you can use with this stack.
```

## How the skill fills it

- `{{DATE}}` from `date "+%Y-%m-%d"`
- Agent names + IDs from `~/.claude/managed-agents/agents/*.txt`
- Routines from `~/.claude/managed-agents/routines/*.txt`
- Models from `references/business-outcome-presets.json` lookup by preset id
- Costs from preset `estimated_cost_per_month` field
- Connector tier decisions logged by `connector-wizard.sh` during Phase 6 of the orchestrator flow

## Append to ship.log

After writing the handoff, append one line per agent:

```
{{ISO_DATE}}\t{{agent_id}}\t{{preset_id}}\t{{model}}\t{{routine_id}}\t{{cost_estimate}}\tship
```

Format: tab-separated, one line per deploy, never edited (audit trail).

## Pairs with the ai-ops-architect handoff

If the agent was built via `/ai-ops-architect`, the orchestrator generates its own combined handoff (workflows + agents in one table). This per-agent handoff is the slice for managed-agents only and rolls up into the orchestrator's view.
