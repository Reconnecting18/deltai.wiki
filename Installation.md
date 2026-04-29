# Installation

These steps match the [main repository](https://github.com/Reconnecting18/deltai) layout. **Linux** is the target platform; use a normal user account (no root for the app itself).

---

## 1. System prerequisites

- **Python 3.11+**
- **Git** (to clone the repo)
- **Ollama** — install from [ollama.com](https://ollama.com/) and pull the model tags you plan to use, or use the project’s [modelfiles](https://github.com/Reconnecting18/deltai/tree/main/modelfiles) and `ollama create` as described in the repo docs

---

## 2. Python environment and package

```bash
cd deltai   # your clone of Reconnecting18/deltai
python3 -m venv venv
source venv/bin/activate
pip install -U pip
pip install -e ".[dev]"
```

`pip install -e .` installs the `delta` / `deltai` / `delta-daemon` / `arch-update-guard` / `deltai-mcp` entry points from [pyproject.toml](https://github.com/Reconnecting18/deltai/blob/main/pyproject.toml).

---

## 3. Project app (full stack, TCP :8000)

Used for: NDJSON `POST /chat`, ingest, training, dashboard, WebSocket, Arch Update Guard HTTP, extensions.

```bash
cd project
cp .env.example .env
# edit .env — see [[Configuration]]
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open the dashboard or use `curl` against `http://127.0.0.1:8000/`. **Bind to loopback** unless you understand the security implications (no default auth on `/chat`).

Optional Rich REPL (expects the same backend up):

```bash
cd project
python cli.py
```

---

## 4. delta-daemon (UDS) + systemd (optional)

The packaged daemon speaks **HTTP over a Unix domain socket**, not TCP 8000.

- Copy the unit: `systemd/user/delta-daemon.service` from the repo to `~/.config/systemd/user/`
- `systemctl --user daemon-reload`
- `systemctl --user enable --now delta-daemon`
- `journalctl --user -u delta-daemon -f`

Use the **deltai** CLI against the running daemon:

```bash
deltai health
deltai execute "your natural language request"
deltai paths
```

Override socket paths with `DELTA_DAEMON_SOCKET` / `DELTA_IPC_SOCKET` if needed.

---

## 5. After install

- Run verification from `project/` with venv active: `python tests/verify_full.py` (and stress/resource suites if you change core behavior) — see [AGENTS.md](https://github.com/Reconnecting18/deltai/blob/main/AGENTS.md) and [CLAUDE.md](https://github.com/Reconnecting18/deltai/blob/main/CLAUDE.md) in the repo.
- For Arch-specific update tooling, see [[Arch-Update-Guard]] (requires the **project** server for HTTP routes, and the `arch-update-guard` console script for CLI parity).

Related: [[Configuration]], [[Architecture]], [[CLI-and-terminal]]
