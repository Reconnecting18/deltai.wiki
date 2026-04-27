# Arch Update Guard

**Arch Update Guard** helps you make **informed, evidence-backed** decisions before and after `pacman` updates on Arch Linux. It:

- Gathers **pending updates** (e.g. `checkupdates` / `pacman -Qu`) and optional **reverse-dependency** hints
- Fetches **official Arch news** (RSS) and can attach optional **ArchWiki** snippets, then can **ingest a digest** into DeltAI RAG for the assistant
- Records **snapshots** (installed package sets, key `/etc` state, Ollama tags, optional SQLite copy)
- **Compares** snapshots and caches diffs
- Produces **rollback plans**; execution is explicit and can touch `/etc` (often root)

The implementation lives in [`project/core/arch_update_guard/`](https://github.com/Reconnecting18/deltai/tree/main/project/core/arch_update_guard) in the main repo. It is part of the **core** app (not a loose extension) but is **Arch-specific** by nature.

**Requirements:** A running **project** FastAPI server (TCP) for the HTTP API. The `arch-update-guard` **CLI** resolves `project/` on disk and can run many flows without a browser.

---

## HTTP base URL

All routes are mounted at:

- **Preferred:** `/arch-guard/…`
- **Legacy alias:** `/ext/arch_update_guard/…` (identical)

Set `BASE=http://127.0.0.1:8000` and `AG=$BASE/arch-guard` in examples (adjust host/port to match your `uvicorn`).

---

## Endpoints (summary)

| Method | Path | Role |
|--------|------|------|
| `GET` | `/health` | Liveness: `{ "status": "ok", "module": "core.arch_update_guard" }` |
| `GET` / `PUT` | `/settings` | Get or update mode, enabled flag, auto interval (JSON body on `PUT`) |
| `GET` | `/pending` | Pending updates; query params: `include_reverse_deps`, `reverse_deps_limit` |
| `POST` | `/check` | Run check; body: `create_snapshot`, `label`, `include_reverse_deps` |
| `POST` | `/snapshots` | Create snapshot; body: `kind`, `label`, `include_reverse_deps`, `backup_sqlite` (kinds include `pre_update`, `post_update`, `manual`, `scheduled`, `cli`) |
| `GET` | `/snapshots?limit&offset` | List snapshots |
| `GET` | `/snapshots/{id}` | Snapshot metadata (404 if missing) |
| `POST` | `/snapshots/compare` | Body: `from_snapshot_id`, `to_snapshot_id` |
| `GET` | `/diffs/{from_id}/{to_id}` | Cached or computed diff |
| `POST` | `/rollback` | Body: `snapshot_id`, `dry_run` (default true), `apply_etc` (rollback execution / `/etc` writes when allowed) |
| `GET` | `/rollback/jobs?limit` | Recent rollback job rows |
| `POST` | `/refresh-news` | Body: `wiki_query` (optional ArchWiki search phrase), `force` — refreshes news digest toward RAG |

**Example (health):** `curl -fsS "$AG/health"`

**Example (refresh + wiki):** `POST /refresh-news` with JSON `{"wiki_query":"mkinitcpio","force":false}`

Full `curl` samples are in the shipped `deltai reference --topic arch-http` text.

---

## `arch-update-guard` CLI (host)

The console script uses the same core logic. Important flags (non-exhaustive; use `--help` for full detail):

- `--mode {auto,manual}` — persist scheduler mode in SQLite
- `--interval SEC` — auto-check interval (minimum enforced in code)
- `--check` — run pending check; combine with `--snapshot`, `--label`
- `--list-snapshots` / `--show-snapshot ID` / `--diff A B` / `--rollback ID`
- Rollback: `--dry-run` (default plan only), `--no-dry-run` to execute staging; `--apply-etc` for writing `/etc` (root)

**Examples:**

```text
arch-update-guard --check
arch-update-guard --check --snapshot --label pre-update
arch-update-guard --list-snapshots
arch-update-guard --diff SNAP_A SNAP_B
arch-update-guard --rollback SNAP_ID
arch-update-guard --rollback SNAP_ID --no-dry-run
```

`DELTAI_PROJECT_ROOT` or `DELTA_PROJECT_ROOT` should point at the **parent of `project/`** if the tree is not found automatically.

---

## LLM tool names (orchestrator / `POST /chat`)

These are **not** separate shell binaries. The model invokes them when the Arch guard tools are in the tool schema:

| Tool name | Role |
|-----------|------|
| `arch_pending_updates_report` | List pending upgrades with optional reverse-deps (`pactree`) |
| `arch_refresh_news_digest` | News RSS + optional ArchWiki snippet → digest **ingested to RAG** (source `arch_news`) |
| `arch_create_update_snapshot` | Create a snapshot; returns `snapshot_id` |
| `arch_compare_snapshots` | Compare two snapshot IDs (packages + `/etc` changes) |
| `arch_rollback_plan` | Plan rollback from a snapshot; `dry_run` defaults to true |

**CLI approximation:** `deltai execute 'Give me the arch pending updates report'`

**Note:** Destructive operations still follow host rules — plans are JSON; **you** confirm shell steps when appropriate. Treat rollback execution and `/etc` apply with the same care as any system administration.

---

## Safety notes

- **Default rollback `dry_run: true` over HTTP** — read the JSON plan before executing.
- **`apply_etc` and non-dry-run** can change the system; understand Arch packaging and snapshot boundaries before use.
- **Rate limits** on news refresh may apply; `force` exists for bypass in-tool.

See also: [[CLI-and-terminal]], [[Architecture]], [[Tools-and-API-surface]]
