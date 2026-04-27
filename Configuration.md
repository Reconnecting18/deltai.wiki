# Configuration

DeltAI is driven by **environment variables** and `project/.env` (loaded when running the FastAPI app from `project/`). The canonical template is [`project/.env.example`](https://github.com/Reconnecting18/deltai/blob/main/project/.env.example) in the main repo. This page is a **summary**; the example file and [CLAUDE.md](https://github.com/Reconnecting18/deltai/blob/main/CLAUDE.md) stay authoritative for a full list.

---

## Ollama and models

| Variable | Purpose |
|----------|---------|
| `OLLAMA_URL` | Base URL for Ollama (default `http://127.0.0.1:11434` in example) |
| `DELTAI_STRONG_MODEL` / `DELTAI_MODEL` / `DELTAI_SIM_MODEL` | Model names (or tags) the router uses for “strong”, default, and similar roles |
| `DELTAI_OLLAMA_TEMPERATURE`, `DELTAI_OLLAMA_TOP_P` | Local sampling (optional) |
| `DELTAI_SPLIT_SYNTH_MODEL`, `DELTAI_SPLIT_PLANNER_*` | Optional split-workload / planner overrides |

You can point models at `qwen2.5:…` style tags or deltai modelfile names, depending on how you register models in Ollama.

---

## Optional cloud (Anthropic)

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | If unset, cloud paths stay unused |
| `CLOUD_BUDGET_DAILY` | Daily spend cap (example default in repo) |
| `ANTHROPIC_SONNET_MODEL`, `ANTHROPIC_OPUS_MODEL` | Model IDs for cloud routing |

`CLOUD_ENABLED` appears in `.env.example`; set according to your intent.

---

## Intelligence and RAG (examples)

| Variable | Purpose |
|----------|---------|
| `REACT_ENABLED`, `REACT_MAX_ITERATIONS` | ReAct reasoning loop |
| `RAR_ENABLED`, `SMART_HISTORY_ENABLED` | Retrieval / history features |
| `KNOWLEDGE_GAP_DETECTION` | Gap detection on quality signals |
| `WARM_TO_COLD_AGE_SEC` | RAG warm→cold age threshold |
| `INGEST_QUEUE_MAX` | Ingest backpressure (queue size) |
| `VRAM_TIER_*_MIN_MB` | Router VRAM tier thresholds |

---

## Security and network exposure

| Variable | Purpose |
|----------|---------|
| `DELTAI_INGEST_API_KEY` | When set, ingest-related routes require `X-Deltai-Ingest-Key` or `Authorization: Bearer` |
| `DELTAI_CORS_ORIGINS` | Comma-separated browser origins; unset often means permissive default — tighten if you change bind address |

**Posture:** The project app is intended for **127.0.0.1**. There is **no app-level auth** on `POST /chat` by default. Anything that can reach the port can drive tools (including `run_shell`), which is **arbitrary code execution** for that Unix user. Do not expose raw `:8000` to a network without a reverse proxy, firewall, and/or auth you trust.

MCP (optional; install with `pip install -e ".[mcp]"`):

- `DELTAI_MCP_HTTP_ENABLE`, `DELTAI_MCP_HTTP_PATH`, `DELTAI_MCP_HTTP_KEY` — optional HTTP MCP mount on the same FastAPI app

---

## SQLite and data dirs

| Variable | Purpose |
|----------|---------|
| `DELTA_SQLITE_PATH` / legacy `SQLITE_PATH` | SQLite file for history and analytics (see systemd example) |
| `DELTA_DATA_DIR`, `DELTA_CONFIG_DIR`, `DELTA_CACHE_DIR` | XDG-style overrides for the installed package and daemon |

AI reports and paths are documented in `CLAUDE.md` (`DELTA_REPORTS_DIR`, `DELTA_AI_REPORTS=0`, etc.).

---

## Training (optional)

| Variable | Purpose |
|----------|---------|
| `HF_BASE_MODEL` | Base for QLoRA-style workflows |
| `DAILY_TRAIN_ENABLED` | Nightly training automation (off by default) |
| `SMART_CAPTURE_ENABLED` | Training data capture behavior |

---

## Next steps

- Copy `project/.env.example` to `project/.env` and edit
- See [[Installation]] and [[Architecture]]
- Arch Update Guard does **not** add separate env keys beyond normal SQLite / project app usage — see [[Arch-Update-Guard]]
