<div align="center">

# 🤖 Free Agent

**Autonomous AI coding agent for VS Code — powered entirely by free OpenRouter LLMs**

[![License: PolyForm NC](https://img.shields.io/badge/License-PolyForm%20NC%201.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-placeholder-orange)](https://github.com/chf3198/free-agent)
[![Platform](https://img.shields.io/badge/platform-VS%20Code-007ACC)](https://code.visualstudio.com)

*A VS Code extension that runs an autonomous coding agent loop using free-tier OpenRouter models with automatic failover — no API costs, persistent session memory, and a hardened EXPLORE→PLAN→IMPLEMENT→GATE→REFLECT→COMMIT workflow.*

</div>

---

## What This Will Be

A VS Code extension wrapping a local agent orchestrator that:

- **Drives free LLMs** through [OpenRouter](https://openrouter.ai) with automatic failover across the free tier
- **Maintains persistent memory** across VS Code sessions via a rolling session journal — no cold-start amnesia
- **Executes tools autonomously**: bash, file read/write, git status/commit, test runner
- **Enforces a hardened workflow loop**: EXPLORE → PLAN → IMPLEMENT → GATE → REFLECT → COMMIT
- **Self-heals on test failures**: if the gate command exits non-zero, it loops back to fix rather than stopping

## Free Model Failover Chain

| Priority | Model | Strength |
|---|---|---|
| 1 | `deepseek/deepseek-r1:free` | Reasoning, coding, self-critique |
| 2 | `google/gemini-2.0-flash-exp:free` | Speed, large context, tool use |
| 3 | `meta-llama/llama-3.3-70b-instruct:free` | General coding |
| 4 | `qwen/qwen-2.5-coder-32b-instruct:free` | Code-specific tasks |
| 5 | `mistralai/mistral-small:free` | Fast fallback |

Failover triggers on: rate limit (429), timeout, or empty/truncated response.

## Planned Architecture

```
free-agent/
  vscode-extension/       ← VS Code extension host (commands, status bar, UI)
  agent/
    run.py                ← main loop: task → LLM → tools → reflect → commit
    models.py             ← failover chain across OpenRouter free tier
    tools.py              ← bash(), read_file(), write_file(), git_commit()
    memory.py             ← rolling session journal + task queue (JSON)
    prompt.py             ← context assembly: instructions + journal + task
  .github/
    copilot-instructions.md
```

## Status

**Placeholder** — architecture designed, implementation not yet started.

---

## License

**[PolyForm Noncommercial 1.0.0](LICENSE)** — free for personal, educational, and non-commercial use.

Commercial use requires a paid license. Contact [curtisfranks@gmail.com](mailto:curtisfranks@gmail.com).
