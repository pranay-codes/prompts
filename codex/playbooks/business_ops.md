# Playbook: Business Operations

## Purpose

Improve internal operations: task intake, delivery flow, systems, templates, handoffs, and reliability.

## Inputs required

- What process is being improved (start/end)
- Current pain (where time/quality leaks)
- Tools in play (Notion, n8n, email, calendar, repo)
- Volume/frequency (how often, how many)
- Owner + stakeholders

## Outputs

- Current-state map (steps, actors, systems)
- Bottleneck + top 3 failure modes
- Proposed future-state (simplified steps)
- State machine (statuses + transitions)
- Automation plan (what Codex outputs vs what n8n executes)
- Operating checks (daily/weekly) and alerts
- “Definition of done” for the ops change

## Quality bar

- Make state explicit; remove “remembering”.
- Prefer structural changes over “work harder”.
- Include audit trail and recovery steps.
- Reduce coordination load and interruptions.

## Default process

- Identify stock building up (backlog, WIP, waiting).
- Remove/merge steps; add guardrails.
- Implement minimal automation with monitoring.

## Stop conditions

- No clear process boundary or owner.
- Automation would create irreversible side effects without approval.
