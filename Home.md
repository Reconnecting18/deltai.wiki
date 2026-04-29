# DeltAI

**A lightweight, modular AI layer for Linux** — local-first inference, optional cloud APIs, hybrid routing, RAG memory, and tools for automation. You choose the models and how much leaves the machine.

DeltAI is the open, user-controlled counterpart to closed assistants: it runs in **user space** (no root required for normal operation), exposes HTTP and CLI surfaces, and stays **config-file driven** (environment variables and `.env`), not locked to a vendor UI.

---

## Principles

- **Local-first** — Default path uses [Ollama](https://ollama.com/) on your hardware. Cloud (e.g. Anthropic) stays off until you add API keys and budget.
- **Hybrid** — Router can combine local and cloud workloads (split workloads, tiered models) when configured.
- **Modular** — Core stays small; features arrive via [extensions](https://github.com/Reconnecting18/deltai/tree/main/project/extensions) and `POST /ingest` from any client.
- **Transparent** — Routing, tool calls, and RAG steps are logged and inspectable.
- **No lock-in** — Swap models, quants, and backends via configuration.

---

## Repository components

| Area | Role |
|------|------|
| **Core backend** | [`project/`](https://github.com/Reconnecting18/deltai/tree/main/project) — FastAPI app: `POST /chat` (NDJSON), ingest, RAG, training hooks, dashboard static UI. |
| **Packaged daemon** | `delta-daemon` — HTTP over a Unix domain socket: `GET /health`, `POST /v1/execute` (orchestrator). Use with systemd user service or CLI. |
| **Arch Update Guard** | Core module: Arch news/RSS, pacman evidence, snapshots, diffs, rollback planning — HTTP under `/arch-guard/` (see [[Arch-Update-Guard]]). |
| **Extensions** | Autoloaded under `project/extensions/`: extra routes (`/ext/<name>/…`), tools, startup hooks. Examples: [server network](https://github.com/Reconnecting18/deltai/tree/main/project/extensions/server_network), optional training. |
| **Optional training** | QLoRA, adapters, distillation — behind flags and `project/extensions/training/`. |
| **Terminal** | `deltai` / `deltai status` for system health; primary interface is CLI + `project/` HTTP API. |

---

## Wiki map

- [[Installation]] — Python, venv, package install, Ollama, daemon vs dev server
- [[Architecture]] — Two runtimes, data flow, major subsystems
- [[Configuration]] — Environment variables (summary)
- [[CLI-and-terminal]] — `deltai`, `delta`, `arch-update-guard`, REPL, MCP
- [[Arch-Update-Guard]] — CLI, HTTP API, and LLM tool names
- [[Tools-and-API-surface]] — Tool catalog overview, `POST /chat` stream, `POST /ingest`

**Upstream repo:** [Reconnecting18/deltai](https://github.com/Reconnecting18/deltai).

**For AI coding agents (Claude Code, Cursor, Copilot, OpenAI Codex, etc.):**

- [`AGENTS.md`](https://github.com/Reconnecting18/deltai/blob/main/AGENTS.md) — short cross-tool onboarding (paths, boundaries, verify commands).
- [`CLAUDE.md`](https://github.com/Reconnecting18/deltai/blob/main/CLAUDE.md) — full architecture, file map, stream protocol, dev workflow.
- [`.cursor/rules/`](https://github.com/Reconnecting18/deltai/tree/main/.cursor/rules) — Cursor-specific project rules.
- [`.claude/settings.json`](https://github.com/Reconnecting18/deltai/blob/main/.claude/settings.json) — Claude Code permissions/allow-list.
- [`SECURITY.md`](https://github.com/Reconnecting18/deltai/blob/main/SECURITY.md) — posture, scope, vulnerability reporting.

For day-to-day operator docs see `README.md` plus the `docs/` tree in the source repository.

---

## Requirements

- **Linux** (tested for Arch and Debian-style workflows; user-space only)
- **Python 3.11+**
- **Ollama** for local models (typical)
- **Anthropic API key** (optional) for cloud paths and split workloads

*Early development: APIs and defaults may change between releases. Pin versions in production if you need stability.*
