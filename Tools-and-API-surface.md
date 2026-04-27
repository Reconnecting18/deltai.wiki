# Tools and API surface

This page summarizes what the **LLM** can call (core tools, extensions) and the main **HTTP** surfaces. Tool schemas live in [`project/tools/definitions.py`](https://github.com/Reconnecting18/deltai/blob/main/project/tools/definitions.py) in the main repo; `filter_tools()` narrows the active set per query. Extensions can merge more tools at runtime.

---

## Core tool groups (illustrative)

| Category | Examples (names in schema) |
|----------|----------------------------|
| **Filesystem** | `read_file`, `write_file`, `list_directory` |
| **Execution** | `run_shell` — runs `bash -c` as the same Unix user as DeltAI; **not a sandbox**; blocklist is best-effort only |
| **System** | `get_system_info` |
| **RAG** | `search_knowledge`, `memory_stats` |
| **Web (when enabled in build)** | `web_search`, `fetch_url` |
| **Computation** | `calculate`, `summarize_data`, `lookup_reference`, `solve_math` |
| **Diagnostics / control** | `self_diagnostics`, `manage_ollama_models`, `repair_subsystem`, `resource_status`, `manage_adapters` |
| **Session helpers** (optional) | e.g. `get_session_status` and related — see repo for current list |

**Arch Update Guard** adds tools such as `arch_pending_updates_report`, `arch_refresh_news_digest`, `arch_create_update_snapshot`, `arch_compare_snapshots`, `arch_rollback_plan` when core loads that module — see [[Arch-Update-Guard]].

**Server network** extension (if enabled and path matches) exposes `server_network_*` tools: inventory, probe, bounded remote `run_command` / `run_script` over SSH for configured hosts. See `project/extensions/server_network/` in the repo.

---

## `POST /chat` (project app, TCP)

- **Request:** send a user message; response is **NDJSON** (one JSON object per line), not a single JSON blob.
- **Events (examples):** `route` (model/tier), `session`, `rag`, `split_phase`, `tool` / `result` / `retry`, `react`, `clarify`, `text`, `emergency`, `done`, `error`

Full event list: “Stream Protocol” in [CLAUDE.md](https://github.com/Reconnecting18/deltai/blob/main/CLAUDE.md) in the main repository.

**Security:** The chat endpoint is typically **unauthenticated** on localhost. Same caveats as `run_shell` — do not expose to untrusted networks.

---

## `POST /v1/execute` (packaged daemon, UDS)

- **Request/response:** Single JSON; used by the **orchestrator** behind `deltai execute`. Not a streaming chat protocol.
- Stays separate from the rich NDJSON `POST /chat` on `:8000`.

---

## `POST /ingest` and plugins

- External services, cron jobs, or scripts can **push text or structured content** for RAG. Domain-specific parsers for random file formats are **out of scope** for core — you normalize upstream and `POST` what DeltAI should remember.
- Optional **`DELTAI_INGEST_API_KEY`** on ingest and related routes when set — see [[Configuration]].

**Extension routes** live under `/ext/<extension_name>/…` when an extension registers a router. Arch guard prefers `/arch-guard/` but keeps `/ext/arch_update_guard/` as an alias.

---

## WebSocket

- `/ws/alerts` — can forward tagged ingest events to connected dashboard clients (see `CLAUDE.md`).

---

## Further reading

- [CLAUDE.md](https://github.com/Reconnecting18/deltai/blob/main/CLAUDE.md) — full protocol, persistence paths, development workflow
- [Extensions README](https://github.com/Reconnecting18/deltai/blob/main/project/extensions/README.md) — how to add tools and routes
- [[Configuration]] — environment variables
- [[CLI-and-terminal]] — `deltai reference`, REPL, MCP
