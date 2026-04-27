# Architecture

DeltAI splits into **two runtimes** that are easy to confuse. They share concepts (orchestrator, models) but **not** the same network surface or feature set.

---

## Two runtimes

| Runtime | Process | Bind | Typical use |
|---------|---------|------|-------------|
| **Project FastAPI** | `uvicorn main:app` from `project/` | TCP `127.0.0.1:8000` (default) | Development, full stack: NDJSON `POST /chat`, ingest, training, WebSocket, dashboard, Arch Update Guard HTTP, extensions |
| **Packaged daemon** | `delta-daemon` | Unix domain socket (`DELTA_DAEMON_SOCKET`, default under `$XDG_RUNTIME_DIR/deltai/`) | Production-style CLI: `deltai health`, `deltai execute` → `GET /health`, `POST /v1/execute` (JSON, not NDJSON stream) |

**Rule of thumb:** Examples that `curl` port `8000` or stream chat events target the **project** app. The `deltai` CLI talks to the **daemon** over UDS unless you are using something else explicitly.

```mermaid
flowchart LR
  subgraph clients [Clients]
    CLI[deltai_CLI]
    Browser[Dashboard_curl]
    Scripts[Scripts_ingest]
  end
  subgraph projectApp [Project_FastAPI_8000]
    Chat["POST_chat_NDJSON"]
    Ingest["POST_ingest"]
    Ext["ext_routers"]
  end
  subgraph daemon [delta_daemon_UDS]
    Health["GET_health"]
    Exec["POST_v1_execute"]
  end
  subgraph backends [Inference]
    Ollama[Ollama]
    Cloud[Optional_cloud]
  end
  CLI --> daemon
  Browser --> projectApp
  Scripts --> projectApp
  Chat --> backends
  Exec --> backends
```

---

## Major subsystems (project app)

- **Router (`project/router.py`)** — VRAM detection, tier (A / AB / B / C), quantization selection, partial GPU offload, optional cloud budget enforcement and feedback.
- **Chat / ReAct (`project/main.py`)** — Streaming chat, ReAct loop (think / act / observe), tool execution, optional split workload and cloud paths.
- **Tools (`project/tools/`)** — JSON schemas in `definitions.py`; `executor.py` runs tools with safety checks (not a sandbox — see [[Tools-and-API-surface]]).
- **RAG / memory (`project/memory.py`)** — ChromaDB hot/warm storage, cold tier in SQLite, ingest pipeline with TTL and source tags.
- **Persistence (`project/persistence.py`)** — SQLite: conversation history, traces, quality scores, routing feedback, cloud budget, etc.
- **Quality (`project/quality.py`)** — Heuristic scoring to drive capture, routing feedback, and gap detection.
- **Ingest** — Async queue, batch embed, backpressure (e.g. HTTP 429 when overloaded). External systems push context via `POST /ingest`; domain logic stays **outside** the core.
- **Resource self-manager** — Background loop: VRAM lifecycle, thermal hints, process priority, circuit breaker, compaction.
- **Extensions** — Loaded after core init; optional FastAPI routers at `/ext/<name>/…`, extra tools, `register_handler` hooks.
- **Core cross-cutting modules** — e.g. **Arch Update Guard** (`project/core/arch_update_guard/`) mounted at `/arch-guard/…` (and legacy `/ext/arch_update_guard/…`).

---

## Data and configuration

- **Config** — `project/.env` (from `project/.env.example`) for the dev server; XDG-style dirs for the installed package (`DELTA_DATA_DIR`, `DELTA_CONFIG_DIR`, …).
- **Runtime data** — Default under XDG data home (e.g. Chroma, SQLite, reports). Not committed; see `data/` in dev (often gitignored).

---

## Where to read more

- Repository layout and file map: [CLAUDE.md](https://github.com/Reconnecting18/deltai/blob/main/CLAUDE.md) in the main repo
- Stream event types for `POST /chat`: same file, “Stream Protocol”
- Systemd user unit: `systemd/user/delta-daemon.service` in the repo

See also: [[Installation]], [[Configuration]], [[CLI-and-terminal]]
