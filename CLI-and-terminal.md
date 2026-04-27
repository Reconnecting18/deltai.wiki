# CLI and terminal

This page lists **console entry points** from the [installed package](https://github.com/Reconnecting18/deltai/blob/main/pyproject.toml) and the **project REPL**. For a copy-paste block covering systemd, UDS, Arch guard curl, and REPL slash commands, run on a machine with deltai installed:

```bash
deltai reference
deltai reference --topic daemon
deltai reference --topic deltai
deltai reference --topic arch-cli
deltai reference --topic arch-http
deltai reference --topic repl
deltai reference --topic tools
```

---

## Two runtimes (short)

- **`delta-daemon`** — HTTP on a **Unix domain socket** — `deltai health`, `deltai execute` use this. **Not** the same as TCP `:8000`.
- **Project FastAPI** — `uvicorn` on `127.0.0.1:8000` — Rich REPL, `curl` examples, `POST /chat` NDJSON, ingest, full extensions.

---

## `deltai` / `delta` (same binary)

| Command | Purpose |
|---------|---------|
| `deltai --help` | Argparse help |
| `deltai version` | Package version |
| `deltai paths` | Resolved XDG data/config/cache, SQLite, daemon and IPC socket paths, Ollama URL |
| `deltai health [--socket PATH]` | `GET /health` on the daemon UDS (override `DELTA_DAEMON_SOCKET`) |
| `deltai execute [--socket PATH] [--session ID] [--json] [WORDS…]` | `POST /v1/execute` — words or **stdin** if non-TTY (e.g. `echo 'status' \| deltai execute`) |
| `deltai ipc [--ipc-socket PATH] …` | One line-delimited JSON request on the IPC socket (`DELTA_IPC_SOCKET`) |
| `deltai plugin install NAME [--module STEM]` | Enable a plugin in `extensions.toml` (module under `~/.local/share/deltai/plugins/` or `DELTA_DATA_DIR` plugins path) |
| `deltai plugin unload NAME` | Disable a plugin; restart daemon to fully unload |
| `deltai reference [--topic TOPIC]` | Full terminal reference (`all`, `daemon`, `deltai`, `arch-cli`, `arch-http`, `repl`, `tools`) |

**Environment (common):** `DELTA_DAEMON_SOCKET`, `DELTA_IPC_SOCKET`, `DELTA_DATA_DIR`, `DELTA_CONFIG_DIR`, `DELTA_CACHE_DIR`, `DELTA_SQLITE_PATH`.

**systemd (user) — typical:**

```text
cp systemd/user/delta-daemon.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now delta-daemon
journalctl --user -u delta-daemon -f
```

(Paths in the main repo: `systemd/user/delta-daemon.service`.)

---

## `arch-update-guard` (host CLI)

Resolves the `project/` tree via `DELTAI_PROJECT_ROOT` / `DELTA_PROJECT_ROOT` (parent of `project/`), walk-up from cwd, or next to the installed package; then runs `project/core/arch_update_guard` logic.

- `arch-update-guard --help`
- Modes: `--mode {auto,manual}`, `--interval SEC`, `--check`, `--snapshot`, `--list-snapshots`, `--show-snapshot ID`, `--diff A B`, `--rollback ID` (with `--dry-run` / `--no-dry-run`, `--apply-etc` for root)

Full command reference: `deltai reference --topic arch-cli` and [[Arch-Update-Guard]].

---

## `deltai-mcp` (optional)

Stdio Model Context Protocol server. Install: `pip install -e ".[mcp]"` from repo root. See `CLAUDE.md` in the main repo and optional HTTP MCP env vars in [[Configuration]].

---

## `project/cli.py` — Rich REPL (TCP :8000)

With the project server running (`uvicorn main:app --host 127.0.0.1 --port 8000`):

```bash
cd project && python cli.py
```

Useful slash commands: `/help`, `/health`, `/stats`, `/budget`, `/resources`, `/memory`, `/history`, `/clear`, `/events`, `/quit` — any other line is sent to `POST /chat` as a streaming request.

**Reference:** `deltai reference --topic repl`

---

## Related wiki pages

- [[Architecture]] — how daemon and project app differ
- [[Arch-Update-Guard]] — Arch guard HTTP and LLM tool names
- [[Tools-and-API-surface]] — `run_shell` and security notes
