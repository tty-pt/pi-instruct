> **Archived:** This repository has been retired and consolidated into **[tty-pt/pi-mm](https://github.com/tty-pt/pi-mm)**, which now includes the minimal Pi `settings.json` quickstart directly in its README.

# Autonomous Pi Coding Stack

A disciplined, autonomous engineering harness built on [Pi Coding Agent](https://github.com/earendil-works/pi-coding-agent).

Most tools treat AI like an autocomplete widget. This stack turns Pi into an autonomous software engineer that plans before touching files, remembers architectural invariants across restarts, and validates code with automated test gates.

---

## 60-Second Quickstart

### 1. Install Pi CLI
Requires Node.js 22.19+ (Linux, macOS, or Windows WSL2):
```bash
npm install -g @earendil-works/pi-coding-agent
```

### 2. Download Settings
Download the pre-configured `settings.json`:
```bash
mkdir -p ~/.pi/agent
curl -fsSL https://raw.githubusercontent.com/tty-pt/pi-instruct/main/settings.json -o ~/.pi/agent/settings.json
```

### 3. Launch
```bash
pi
```
Pi automatically downloads, installs, and configures all extensions on first startup. Authenticate with your preferred model provider (e.g. `/login antigravity`, `/login anthropic`, or `/login openai`).

---

## Core Repositories

- **[pi-mm](https://github.com/tty-pt/pi-mm)** — Open-source (BSD-2-Clause) Pi adapter providing unified two-tier persistent memory (`scope: "persistent"`), ephemeral session recall & mipmap compaction (`scope: "session"`), and AST code intelligence (`scope: "code"`), backed by the proprietary/licensed [libmm](https://tty.pt/software/libmm) engine and open-source native C axes ([libcorm](https://github.com/tty-pt/libcorm), [libsepal](https://github.com/tty-pt/libsepal), [liblemma](https://github.com/tty-pt/liblemma), [libislet](https://github.com/tty-pt/libislet), [libjoint](https://github.com/tty-pt/libjoint)). Replaces grep and LSP with instant AST symbol resolution, call graphs, diff blast radius, fault diagnosis, counterfactual guardrails, and cross-session memory.
- **[axil-auren](https://tty.pt/software/axil-auren)** — Proprietary (free-to-use) local C embedding & reflex daemon on port 4242. Evaluates intent and reflex decisions via SIMD cosine dot products in ~5 ms with zero decode tokens and $0 API cost.
- *Note: `pi-quest` has been retired/deactivated; multi-step task tracking now uses the built-in `todo` workflow paired with `pi-mm` persistent memory and worktree stigmergy.*

---

## Optional: System-Wide Native Package Installation (`axil` & open-source C axes)

You can install the open-source `axil` host and C axes system-wide via the tty.pt package repositories (proprietary engines `axil-auren` and `libmm` are distributed separately under their respective licenses):

```bash
# Ubuntu / Debian / WSL2:
wget -qO- https://tty.pt/apt/keyrings/archive-key.gpg | sudo tee /etc/apt/keyrings/ttypt.asc > /dev/null
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/ttypt.asc] https://tty.pt/deb stable main" | sudo tee /etc/apt/sources.list.d/ttypt.list
sudo apt update && sudo apt install -y axil libcorm libjoint liblemma libsepal libislet

# macOS (Homebrew):
brew tap tty-pt/tap https://github.com/tty-pt/tap.git
brew install axil libcorm libjoint liblemma libsepal libislet
```

Start the local embedding daemon manually if `axil-auren` is installed (defaults to `bge-base` for embeddings and decision judging):
```bash
auren-server
```
*(If `axil-auren` is not running, extensions automatically fall back to deterministic local heuristics without crashing).*

---

## Daily Hotkeys & Core Workflows

| Key / Command | Action |
| :--- | :--- |
| `Shift + Down` | Open Background Tasks Dock (`pi-background-tasks`) |
| `Ctrl + Shift + T` | Toggle Todo Task HUD (`rpiv-todo`) |
| `memory_recall` | Instant AST symbol lookup, call graphs, diff blast radius, session turns, & persistent lore (`pi-mm`) |
| `memory_record` | Commit verified invariants, standing directives, and bug resolutions to persistent memory (`pi-mm`) |
| `memory_review` | Inspect evidence DAGs and transition factual lifecycle status (`pi-mm`) |
| `bg_run` | Execute long-running test suites and builds asynchronously |

---

## Included Templates

- [`settings.json`](settings.json) / [`templates/settings.json`](templates/settings.json) — Pre-configured Pi package list and compaction defaults.
- [`templates/setup.sh`](templates/setup.sh) — Automated CLI installation and `~/.pi/agent/settings.json` bootstrap script.
- [`templates/AGENTS.md`](templates/AGENTS.md) — Starter agent instruction template.
- [`templates/pi-vcc-config.json`](templates/pi-vcc-config.json) — Default `pi-vcc` configuration.

## License

BSD-2-Clause — See [`LICENSE`](LICENSE).
