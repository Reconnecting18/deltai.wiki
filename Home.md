<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DeltAI</h1>
<p><strong>A lightweight, modular AI infrastructure platform for Linux power users.</strong></p>
<p>DeltAI is a personal AI platform built around the philosophy that your AI stack should be yours — configurable, composable, and fully under your control. Inspired by the Unix ethos, DeltAI is a suite of focused tools that each do one thing well, designed to be extended, scripted, and integrated into any Linux environment.</p>
<hr>
<h2>Overview</h2>
<p>DeltAI provides a local-first AI backend with optional cloud fallback, alongside a growing collection of standalone system tools powered by that backend. Whether you're automating maintenance tasks, building custom AI workflows, or integrating AI into your existing scripts, DeltAI gives you the primitives to do it without locking you into a service.</p>
<p><strong>Core design principles:</strong></p>
<ul>
<li><strong>Local-first</strong> — Ollama-backed inference runs on your hardware. No data leaves your machine by default.</li>
<li><strong>Modular</strong> — Every tool is independent. Install only what you need.</li>
<li><strong>Configurable</strong> — Behavior is defined by config, not hardcoded. Swap models, endpoints, and backends freely.</li>
<li><strong>Composable</strong> — Tools are scriptable and interoperable. Pipe them, cron them, extend them.</li>
</ul>
<hr>
<h2>Platform Components</h2>

Component | Description | Status
-- | -- | --
delta-linux | Core backend — local Ollama inference, Anthropic fallback, FastAPI server, peer networking | Active
arch-update-guard | Automated Arch Linux update safety tool | Active
server-maintainer | Server health monitoring and maintenance automation | Active


<blockquote>
<p>Additional tools are documented under their respective wiki pages as they are released.</p>
</blockquote>
<hr>
<h2>Getting Started</h2>
<p>If you're new to DeltAI, the recommended path is:</p>
<ol>
<li><strong>Install the core backend</strong> → <a href="https://claude.ai/chat/delta-linux-installation"><code>delta-linux</code> Installation</a></li>
<li><strong>Install tools</strong> — see the <a href="https://claude.ai/chat/Tools">Tools</a> page for a full list with install guides</li>
<li><strong>Configure your environment</strong> → <a href="https://claude.ai/chat/Configuration">Configuration Reference</a></li>
</ol>
<hr>
<h2>Navigation</h2>
<ul>
<li><a href="https://claude.ai/chat/Tools">Tools</a> — All available DeltAI tools and their install guides</li>
<li><a href="https://claude.ai/chat/Configuration">Configuration</a> — Global config reference and environment variables</li>
<li><a href="https://claude.ai/chat/Architecture">Architecture</a> — How the platform backend works</li>
<li><a href="https://claude.ai/chat/Contributing">Contributing</a> — Project conventions and contribution notes</li>
</ul>
<hr>
<h2>Requirements</h2>
<ul>
<li>Linux (Arch, Debian/Ubuntu, and derivatives supported)</li>
<li>Python 3.11+</li>
<li><a href="https://ollama.com/">Ollama</a> (for local inference)</li>
<li>Anthropic API key <em>(optional — required only for cloud fallback)</em></li>
</ul>
<hr>
<p><em>DeltAI is a personal project under active development. APIs and tool interfaces may change between releases.</em></p></body></html><!--EndFragment-->
</body>
</html># DeltAI

**A lightweight, modular AI infrastructure platform for Linux power users.**

DeltAI is a personal AI platform built around the philosophy that your AI stack should be yours — configurable, composable, and fully under your control. Inspired by the Unix ethos, DeltAI is a suite of focused tools that each do one thing well, designed to be extended, scripted, and integrated into any Linux environment.

---

## Overview

DeltAI provides a local-first AI backend with optional cloud fallback, alongside a growing collection of standalone system tools powered by that backend. Whether you're automating maintenance tasks, building custom AI workflows, or integrating AI into your existing scripts, DeltAI gives you the primitives to do it without locking you into a service.

**Core design principles:**

- **Local-first** — Ollama-backed inference runs on your hardware. No data leaves your machine by default.
- **Modular** — Every tool is independent. Install only what you need.
- **Configurable** — Behavior is defined by config, not hardcoded. Swap models, endpoints, and backends freely.
- **Composable** — Tools are scriptable and interoperable. Pipe them, cron them, extend them.

---

## Platform Components

| Component | Description | Status |
|---|---|---|
| `delta-linux` | Core backend — local Ollama inference, Anthropic fallback, FastAPI server, peer networking | Active |
| `arch-update-guard` | Automated Arch Linux update safety tool | Active |
| `server-maintainer` | Server health monitoring and maintenance automation | Active |

> Additional tools are documented under their respective wiki pages as they are released.

---

## Getting Started

If you're new to DeltAI, the recommended path is:

1. **Install the core backend** → [`delta-linux` Installation](delta-linux-installation)
2. **Install tools** — see the [[Tools](https://claude.ai/chat/Tools)](Tools) page for a full list with install guides
3. **Configure your environment** → [[Configuration Reference](https://claude.ai/chat/Configuration)](Configuration)

---

## Navigation

- [[Tools](https://claude.ai/chat/Tools)](Tools) — All available DeltAI tools and their install guides
- [[Configuration](https://claude.ai/chat/Configuration)](Configuration) — Global config reference and environment variables
- [[Architecture](https://claude.ai/chat/Architecture)](Architecture) — How the platform backend works
- [[Contributing](https://claude.ai/chat/Contributing)](Contributing) — Project conventions and contribution notes

---

## Requirements

- Linux (Arch, Debian/Ubuntu, and derivatives supported)
- Python 3.11+
- [[Ollama](https://ollama.com/)](https://ollama.com) (for local inference)
- Anthropic API key *(optional — required only for cloud fallback)*

---

*DeltAI is a personal project under active development. APIs and tool interfaces may change between releases.*<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DeltAI</h1>
<p><strong>A lightweight, modular AI infrastructure platform for Linux power users.</strong></p>
<p>DeltAI is a personal AI platform built around the philosophy that your AI stack should be yours — configurable, composable, and fully under your control. Inspired by the Unix ethos, DeltAI is a suite of focused tools that each do one thing well, designed to be extended, scripted, and integrated into any Linux environment.</p>
<hr>
<h2>Overview</h2>
<p>DeltAI provides a local-first AI backend with optional cloud fallback, alongside a growing collection of standalone system tools powered by that backend. Whether you're automating maintenance tasks, building custom AI workflows, or integrating AI into your existing scripts, DeltAI gives you the primitives to do it without locking you into a service.</p>
<p><strong>Core design principles:</strong></p>
<ul>
<li><strong>Local-first</strong> — Ollama-backed inference runs on your hardware. No data leaves your machine by default.</li>
<li><strong>Modular</strong> — Every tool is independent. Install only what you need.</li>
<li><strong>Configurable</strong> — Behavior is defined by config, not hardcoded. Swap models, endpoints, and backends freely.</li>
<li><strong>Composable</strong> — Tools are scriptable and interoperable. Pipe them, cron them, extend them.</li>
</ul>
<hr>
<h2>Platform Components</h2>

Component | Description | Status
-- | -- | --
delta-linux | Core backend — local Ollama inference, Anthropic fallback, FastAPI server, peer networking | Active
arch-update-guard | Automated Arch Linux update safety tool | Active
server-maintainer | Server health monitoring and maintenance automation | Active


<blockquote>
<p>Additional tools are documented under their respective wiki pages as they are released.</p>
</blockquote>
<hr>
<h2>Getting Started</h2>
<p>If you're new to DeltAI, the recommended path is:</p>
<ol>
<li><strong>Install the core backend</strong> → <a href="https://claude.ai/chat/delta-linux-installation"><code>delta-linux</code> Installation</a></li>
<li><strong>Install tools</strong> — see the <a href="https://claude.ai/chat/Tools">Tools</a> page for a full list with install guides</li>
<li><strong>Configure your environment</strong> → <a href="https://claude.ai/chat/Configuration">Configuration Reference</a></li>
</ol>
<hr>
<h2>Navigation</h2>
<ul>
<li><a href="https://claude.ai/chat/Tools">Tools</a> — All available DeltAI tools and their install guides</li>
<li><a href="https://claude.ai/chat/Configuration">Configuration</a> — Global config reference and environment variables</li>
<li><a href="https://claude.ai/chat/Architecture">Architecture</a> — How the platform backend works</li>
<li><a href="https://claude.ai/chat/Contributing">Contributing</a> — Project conventions and contribution notes</li>
</ul>
<hr>
<h2>Requirements</h2>
<ul>
<li>Linux (Arch, Debian/Ubuntu, and derivatives supported)</li>
<li>Python 3.11+</li>
<li><a href="https://ollama.com/">Ollama</a> (for local inference)</li>
<li>Anthropic API key <em>(optional — required only for cloud fallback)</em></li>
</ul>
<hr>
<p><em>DeltAI is a personal project under active development. APIs and tool interfaces may change between releases.</em></p></body></html><!--EndFragment-->
</body>
</html># DeltAI

**A lightweight, modular AI infrastructure platform for Linux power users.**

DeltAI is a personal AI platform built around the philosophy that your AI stack should be yours — configurable, composable, and fully under your control. Inspired by the Unix ethos, DeltAI is a suite of focused tools that each do one thing well, designed to be extended, scripted, and integrated into any Linux environment.

---

## Overview

DeltAI provides a local-first AI backend with optional cloud fallback, alongside a growing collection of standalone system tools powered by that backend. Whether you're automating maintenance tasks, building custom AI workflows, or integrating AI into your existing scripts, DeltAI gives you the primitives to do it without locking you into a service.

**Core design principles:**

- **Local-first** — Ollama-backed inference runs on your hardware. No data leaves your machine by default.
- **Modular** — Every tool is independent. Install only what you need.
- **Configurable** — Behavior is defined by config, not hardcoded. Swap models, endpoints, and backends freely.
- **Composable** — Tools are scriptable and interoperable. Pipe them, cron them, extend them.

---

## Platform Components

| Component | Description | Status |
|---|---|---|
| `delta-linux` | Core backend — local Ollama inference, Anthropic fallback, FastAPI server, peer networking | Active |
| `arch-update-guard` | Automated Arch Linux update safety tool | Active |
| `server-maintainer` | Server health monitoring and maintenance automation | Active |

> Additional tools are documented under their respective wiki pages as they are released.

---

## Getting Started

If you're new to DeltAI, the recommended path is:

1. **Install the core backend** → [`delta-linux` Installation](delta-linux-installation)
2. **Install tools** — see the [[Tools](https://claude.ai/chat/Tools)](Tools) page for a full list with install guides
3. **Configure your environment** → [[Configuration Reference](https://claude.ai/chat/Configuration)](Configuration)

---

## Navigation

- [[Tools](https://claude.ai/chat/Tools)](Tools) — All available DeltAI tools and their install guides
- [[Configuration](https://claude.ai/chat/Configuration)](Configuration) — Global config reference and environment variables
- [[Architecture](https://claude.ai/chat/Architecture)](Architecture) — How the platform backend works
- [[Contributing](https://claude.ai/chat/Contributing)](Contributing) — Project conventions and contribution notes

---

## Requirements

- Linux (Arch, Debian/Ubuntu, and derivatives supported)
- Python 3.11+
- [[Ollama](https://ollama.com/)](https://ollama.com) (for local inference)
- Anthropic API key *(optional — required only for cloud fallback)*

---

*DeltAI is a personal project under active development. APIs and tool interfaces may change between releases.*