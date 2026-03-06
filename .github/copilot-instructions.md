# Copilot Instructions — free-agent

## Project Purpose

VS Code extension wrapping an autonomous AI coding agent. The agent uses free OpenRouter LLMs
with failover to drive a persistent, tool-executing coding loop with hardened workflow gates.

## Architecture

```
vscode-extension/     ← VS Code extension host (commands, status bar, settings)
agent/
  run.py              ← main loop: task → LLM → tools → reflect → commit
  models.py           ← failover chain: try each free model in order
  tools.py            ← bash(), read_file(), write_file(), git_commit()
  memory.py           ← rolling session journal + task queue (.session.json)
  prompt.py           ← context assembly: copilot-instructions + journal + task
```

## Critical Constraints — Never Violate

1. **Never hardcode API keys** — read from `~/.config/free-agent/config.json` or env vars only.
2. **Free tier only** — no model in the default chain may have a per-token cost.
3. **Failover is mandatory** — a single model failure must never halt the agent; try the next.
4. **Tool calls use XML schema** — `<tool>bash</tool><input>command</input>` — all free models support this.
5. **Session journal is append-only** — never truncate `.session.json`; summarize old entries instead.

## Free Model Failover Chain (in priority order)

| Priority | Model ID | Trigger to skip |
|---|---|---|
| 1 | `deepseek/deepseek-r1:free` | 429, timeout >60s, empty response |
| 2 | `google/gemini-2.0-flash-exp:free` | 429, timeout >30s |
| 3 | `meta-llama/llama-3.3-70b-instruct:free` | 429, timeout >30s |
| 4 | `qwen/qwen-2.5-coder-32b-instruct:free` | 429, timeout >30s |
| 5 | `mistralai/mistral-small:free` | 429 only |

## Agent Workflow — Non-Negotiable Loop

Every change follows these phases in order. **Never blend phases.**

```
EXPLORE → PLAN → IMPLEMENT → GATE → REFLECT → COMMIT
```

**EXPLORE**: Read relevant files. No edits. Understand before touching.
**PLAN**: Name every file that will change and why.
**IMPLEMENT**: Make the change. After every shell script edit, syntax-check immediately.
**GATE**: All tests must exit 0 — no exceptions, no skips.
**REFLECT**: Read the diff. Ask: *"What did I not test? What fails under rate-limit pressure?"*
**COMMIT**: One logical change per commit.

### The 4-C Rule

> **Code → Critique → Correct → Commit**
> Never go directly Code → Commit. The Critique step is not optional.

### Commit Format

```
type(scope): imperative description

Why this change — the failure mode or requirement that motivated it.
```

Valid types: `fix` `feat` `refactor` `test` `chore` `docs`
Valid scopes: `agent` `models` `tools` `memory` `prompt` `extension`

## Key Reference

- [README.md](../README.md) — architecture overview and model chain
