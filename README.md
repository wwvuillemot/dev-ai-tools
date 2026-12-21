# dev-ai-tools

[![CI](https://github.com/wwvuillemot/dev-ai-tools/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/wwvuillemot/dev-ai-tools/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/wwvuillemot/dev-ai-tools?sort=semver)](https://github.com/wwvuillemot/dev-ai-tools/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

A curated bundle of CLI tools that improve the developer experience when working with AI coding agents. One idempotent `make setup` installs and wires each, across macOS, Linux, and WSL.

**Practices, not just tools.** [`plugins/practices/`](./plugins/practices/) bundles the working habits that decide whether an agent's
output is trustworthy — verification discipline, gates that can actually fail, an autonomy contract,
destructive-action safety, and how to iterate on visual changes without burning rounds. Each was
written after the failure it prevents actually happened. Install them into any repo, in each tool's
native format. In Claude Code it installs as a plugin from this repo's marketplace:

```sh
claude plugin marketplace add wwvuillemot/dev-ai-tools
claude plugin install practices@dev-ai-tools
```

That installs the `practices` plugin only. This repo publishes **two** plugins, each installed by its
own command — see [Claude Code plugins](#claude-code-plugins) for how to install all of them.

For Cursor, Codex, or any other tool, install the same skills into a repo directly. This
**deliberately skips Claude Code** — the plugin above already serves it, and writing both would make
Claude load every skill twice from two sources that drift:

```sh
make install-skills DIR=~/Projects/my-repo
```

Authored once; Cursor reads `.cursor/rules/`, everything else reads `AGENTS.md`. See
[`plugins/practices/README.md`](./plugins/practices/README.md).

**What's included:**

- **[Serena](https://github.com/oraios/serena)** — a semantic code-intelligence MCP server that gives AI tools (Claude Code, Claude Desktop, Cursor, VS Code) IDE-like symbol navigation, refactoring, and code understanding across 40+ languages.
- **[Graphify](https://graphify.net)** — an open-source knowledge-graph *skill* for AI coding assistants. Turns any folder of code, docs, papers, images, or video into a queryable graph.
- **[Backlog.md](https://backlog.md)** — a git-native task/spec/review layer for human+AI collaboration. Tasks are plain markdown files in your repo (no database); an MCP server lets agents create, plan, and finalize work with review checkpoints before code exists.
- **[RTK](https://github.com/rtk-ai/rtk)** — "Rust Token Killer," a CLI proxy that filters and compresses command output to cut LLM token usage by 60–90% on common dev commands.
- **[ReMynd](https://remyndai.com)** — macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

**Claude Code plugins** (each installed separately from `make setup`, and from each other — see [Claude Code plugins](#claude-code-plugins)):

- **[practices](./plugins/practices/)** — five skills covering the working habits that decide whether an agent's output is trustworthy: verify before asserting, gates that must be observed failing, an autonomy contract, destructive-action safety, and visual iteration that doesn't burn rounds.
- **[deep-review](./plugins/deep-review/)** — adversarial, lens-driven code review. Aims the review at what you care about (SOLID/DRY, performance, security, tenancy, governance), verifies every candidate finding by refutation, checks the change against the codebase's existing patterns, and posts inline PR comments.

> 👉 **[USING.md](./USING.md)** — practical guide for verifying and leveraging each tool in an AI-coding session.
> 📓 **[CHANGELOG.md](./CHANGELOG.md)** — release notes. Pin to a specific release with `make update VERSION=vX.Y.Z`.

## Quick start

```bash
git clone https://github.com/wwvuillemot/dev-ai-tools ~/Projects/dev-ai-tools
cd ~/Projects/dev-ai-tools
make setup
```

## Claude Code plugins

This repo is also a Claude Code plugin marketplace. The plugins are **not** installed by `make setup` — they're distributed through Claude Code's own plugin mechanism, which handles versioning and updates natively and needs no clone:

```bash
claude plugin marketplace add wwvuillemot/dev-ai-tools
```

Then install each plugin you want. **To get everything in this repo, run both commands:**

```bash
claude plugin install practices@dev-ai-tools
claude plugin install deep-review@dev-ai-tools
```

| Plugin | Skills it adds | What it does |
|---|---|---|
| [practices](./plugins/practices/) | `verify-before-asserting`, `gates-must-fail-first`, `autonomy-contract`, `safe-actions`, `visual-iteration` | Working habits that decide whether an agent's output is trustworthy. Each written after the failure it prevents actually happened. |
| [deep-review](./plugins/deep-review/) | `deep-review` | Adversarial, lens-driven code review with configurable lenses, refutation-based verification, codebase-pattern awareness, and inline PR delivery. |

Three things that are easy to get wrong:

- **One plugin per command.** `claude plugin install practices@dev-ai-tools deep-review@dev-ai-tools`
  exits 0 and looks like it worked, but installs only the first — extra arguments are ignored with no
  warning. Installing `practices` does **not** bring in `deep-review`; they are separate plugins.
- **Restart Claude Code afterwards.** Plugins load at session start, so a session that was already
  running when you installed them will not see the new skills. This is the usual reason a skill
  "doesn't show up" right after a successful install.
- **Skills are namespaced by plugin** once loaded — they appear as `practices:safe-actions`,
  `deep-review:deep-review`, and so on, not as bare names.

Confirm what actually landed, at any time:

```bash
claude plugin list          # installed plugins, scope, and enabled/disabled
claude plugin marketplace list
```

Both should be non-empty after the commands above; if `claude plugin list` reports "No plugins
installed," the install did not take effect and re-running it will show why.

Update with `claude plugin update`, independently of `make update`. The two install paths are deliberately separate: `make setup` wires CLI tools and MCP servers into your machine, while plugins are content Claude Code loads directly.

## Commands

`make setup` installs everything including a `dev-ai-tools` wrapper on `PATH` (symlinked into `~/.local/bin` by default). From that point on, **you don't need to `cd` back to this repo** — call `dev-ai-tools <subcommand>` from any project directory to wire tools into that project.

### Per-project (run from the target repo)

| Command | Description |
|---|---|
| `dev-ai-tools install-graphify` | Install/update Graphify CLI and wire it into the current project's detected clients (writes `CLAUDE.md` / `AGENTS.md` sections + hooks into the cwd) |
| `dev-ai-tools install-serena` | Scaffold `.serena/` (project.yml + memory templates) in the current directory. Alias: `setup-serena`. |
| `dev-ai-tools check` | Report per-project wiring status for the cwd, plus the global `make check` output |
| `dev-ai-tools update` | `git pull` on the dev-ai-tools repo and re-run `make setup` |
| `dev-ai-tools help` | Show wrapper usage |

### Repo-wide (run from this repo)

| Command | Description |
|---|---|
| `make setup` | Full bootstrap: `uv`, RTK, Serena config + all detected clients, Graphify + per-client wiring, `dev-ai-tools` symlink, language servers |
| `make install-graphify` | Install/update Graphify and offer to wire it into each detected client (targets this repo) |
| `make install-backlog` | Install/update Backlog.md and wire its MCP into each detected client |
| `make install-rtk` | Install/update RTK (brew on macOS when available, else curl) |
| `make install-lsp` | Scan repos, detect languages, prompt per language to install servers |
| `make install-cli` | Symlink `bin/dev-ai-tools` into `$DEV_AI_TOOLS_BIN` (default `~/.local/bin`) |
| `make uninstall-cli` | Remove the `dev-ai-tools` symlink |
| `make setup-projects` | Add `.serena/project.yml` to every project under your projects root |
| `make setup-project DIR=…` | Add `.serena/project.yml` to one project |
| `make update` | Update to latest on `main` and re-run `make setup` — pass `VERSION=<tag>` to pin to a release (e.g. `make update VERSION=v0.5.0`) |
| `make check` | Verify Serena, Graphify, Backlog.md, and RTK are correctly wired in all detected clients |
| `make lint` | Run ShellCheck locally against all shell scripts (same config as CI) |
| `make preflight` | Pre-push checks: working tree clean, lint passes, in sync with origin, no unpushed tags |
| `make cache-clean` | Force `uvx` to re-download Serena on next use |
| `make help` | Show all targets |

`PROJECTS_ROOT` is auto-detected — the first of `~/Projects`, `~/projects`, `~/dev`, `~/src`, `~/code`, `~/work` that exists; set it explicitly if your repos live elsewhere. `DEV_AI_TOOLS_BIN` defaults to `~/.local/bin`. Override any target with:

```bash
make install-lsp PROJECTS_ROOT=/some/other/path
make install-cli DEV_AI_TOOLS_BIN=/usr/local/bin
```

> **macOS note**: `~/.local/bin` is not on `PATH` by default. `make install-cli` and `make setup` will warn with the exact line to add to `~/.zshrc` if needed.

---

## What `make setup` does

1. Detects platform (macOS / WSL / Linux) and displays it
2. Validates prerequisites (`python3`, Xcode CLT on macOS)
3. Installs `uv` (Python package manager) if missing
4. Pre-fetches Serena via `uvx` so first use is fast
5. Installs **RTK** — Homebrew on macOS when available, else the official curl installer (skipped/updated idempotently if already present)
6. Copies `serena_config.yml` → `~/.serena/serena_config.yml`
7. For each detected client, prompts to install or update Serena:
   - **Claude Code** — global MCP (`-s user`, `--project-from-cwd`)
   - **VS Code** — dedicated `mcp.json` (also cleans up stale `settings.json` entries; on WSL also syncs Windows-side config)
   - **Cursor** — `~/.cursor/mcp.json` (Linux-side only on WSL)
   - **Claude Desktop** — `claude_desktop_config.json` (macOS and Windows via WSL)
8. Installs **Graphify** (`uv tool install graphifyy`) and, for each detected client Graphify's CLI supports, prompts to run `graphify <client> install`
9. Installs **Backlog.md** (`brew install backlog-md` on macOS when available, else `npm i -g backlog.md`) and, for each detected client, prompts to register its MCP server (`backlog mcp start`)
10. Symlinks **`dev-ai-tools`** into `~/.local/bin` (override with `DEV_AI_TOOLS_BIN`) so per-project wiring works from any directory
11. Runs `make install-lsp` — scans your projects root, detects languages, and prompts per language to install servers

Verify everything after setup:

```bash
make check
```

---

## Language server installer

`make install-lsp` (also called automatically by `make setup`):

- Scans all repos under your projects root (auto-detected, or `PROJECTS_ROOT=`) for language indicators (`go.mod`, `Cargo.toml`, `tsconfig.json`, `*.py`, etc.) with a progress spinner
- Shows install status — already-installed and bundled servers are labelled
- Prompts individually per language (`Install Go (gopls)? [Y/n]`)
- Declining a language records it in `~/.serena/lsp-skip` so it won't be asked again (delete the file to re-prompt)
- Checks prerequisites before installing (e.g. won't attempt `gopls` if `go` isn't found)

Supported languages: Go, Rust, Python (pyright), TypeScript/JS, Ruby, C/C++, C#/F#, Java, Scala, Kotlin, Haskell, Elixir, Erlang, OCaml, R, Fortran, Nix, Zig, PHP, Ansible, Vue, Solidity, Elm, Lua, Bash/Shell.

---

## What this repo manages

| File | Purpose |
|---|---|
| `Makefile` | Primary interface — all commands |
| `install.sh` | Called by `make setup`; idempotent bootstrap |
| `bin/dev-ai-tools` | Per-project wrapper, symlinked onto `PATH` by `make install-cli` |
| `serena_config.yml` | Global Serena config template, copied to `~/.serena/` at setup |
| `templates/cursor-mcp.json` | Cursor global MCP config (`~/.cursor/mcp.json`) |
| `templates/claude-desktop-mcp.json` | Claude Desktop MCP config (`claude_desktop_config.json`) |
| `templates/vscode-mcp-snippet.json` | VS Code MCP entry merged into user `mcp.json` |
| `scripts/install-graphify.sh` | Installs Graphify CLI + prompts to wire it into each detected client |
| `scripts/install-backlog.sh` | Installs Backlog.md CLI (brew-or-npm) + registers its MCP into each detected client |
| `scripts/install-rtk.sh` | Installs/updates RTK (brew-or-curl) |
| `scripts/install-language-servers.sh` | Interactive language server installer |
| `scripts/setup-project.sh` | Creates `.serena/project.yml` in a single project |
| `scripts/setup-all-projects.sh` | Runs `setup-project.sh` across every project under your projects root |

Serena itself is **not** installed locally — it runs on demand via `uvx`.
Graphify installs as a managed `uv` tool; Backlog.md installs as a native CLI (via brew or npm) and is wired in per-client as an MCP server; RTK installs as a native binary (via brew or the upstream installer).

---

## Supported platforms

| Platform | Status | Notes |
|---|---|---|
| **macOS** (Apple Silicon + Intel) | Fully supported | Xcode Command Line Tools required for `python3`, `git`, `make` |
| **WSL on Windows 11** | Fully supported | Windows-side VS Code and Claude Desktop are configured automatically via `wsl.exe`; Cursor is Linux-side only |
| **Linux** (Ubuntu, Debian, etc.) | Fully supported | |
| **Windows (native)** | Not supported | Use WSL instead |

`make setup` auto-detects the platform and displays it at the top of the run:

```
=======================================================
  Platform detected: macOS (arm64)
=======================================================
```

### Platform-specific behaviour

- **macOS** — validates Xcode CLT is installed; uses `brew` for packages when available; configures Claude Desktop at `/Applications/Claude.app`
- **WSL** — resolves the Windows username (which may differ from `$USER`); syncs VS Code and Claude Desktop configs to the Windows side; wraps `uvx` commands through `wsl.exe` so Windows-native apps can invoke the Linux binary
- **Linux** — uses `apt-get` (with `sudo` when not root) for system packages

## Prerequisites

- macOS, Linux, or WSL on Windows 11
- `make` — ships with macOS (Xcode CLT) and all Linux distros
- `python3` — for JSON merging; ships with macOS and most Linux distros; validated at setup start
- For **Claude Code**: `claude` CLI installed and authenticated
- For **Claude Desktop**: `/Applications/Claude.app` (macOS) or Windows-side install (WSL)
- `uv` is installed automatically by `make setup`

---

## New machine setup

```bash
git clone https://github.com/wwvuillemot/dev-ai-tools ~/Projects/dev-ai-tools
cd ~/Projects/dev-ai-tools
make setup
```

---

## Per-project setup

Each project can have a `.serena/project.yml` for overrides and a `.serena/memories/` folder for Serena's persistent notes about that codebase.

```bash
# All projects under your projects root at once
make setup-projects

# One project
make setup-project DIR=~/Projects/my-repo
```

Both are idempotent — safe to re-run as new projects are added.

---

## How each client uses Serena

### Claude Code CLI

Configured globally with `--project-from-cwd` — Serena auto-detects the project from wherever `claude` is launched.

```bash
cd ~/Projects/my-repo
claude
/mcp   # confirm serena shows as connected
```

### VS Code

Written to the dedicated **user** `mcp.json` with `${workspaceFolder}` — activates automatically for any folder you open. No per-project config needed.

For a per-workspace override, create `.vscode/mcp.json` in the project:

```json
{
  "servers": {
    "serena": {
      "type": "stdio",
      "command": "uvx",
      "args": ["--from", "git+https://github.com/oraios/serena",
               "serena", "start-mcp-server",
               "--context", "ide",
               "--project", "${workspaceFolder}"]
    }
  }
}
```

> **Note:** VS Code previously used `mcp.servers` inside `settings.json`. That location is deprecated. `make setup` automatically migrates to the dedicated `mcp.json` and removes the stale entry from `settings.json`.

### Cursor

Configured globally via `~/.cursor/mcp.json`. Verify: **Cursor Settings → MCP** → `serena` should show as connected.

### Claude Desktop (macOS + Windows via WSL)

- **macOS**: configured via `~/Library/Application Support/Claude/claude_desktop_config.json`
- **WSL**: configured via the Windows-side config at `%APPDATA%/Claude/claude_desktop_config.json`; commands are wrapped through `wsl.exe`

`make setup` detects the app and prompts to install. Restart Claude Desktop after setup to activate.

---

## Configuration

### Global config: `serena_config.yml`

Copied to `~/.serena/serena_config.yml` at setup time. Serena may write runtime state (project list, etc.) back to `~/.serena/` — this stays local and never touches the repo.

To push a config change to all machines: edit `serena_config.yml`, commit, push, then run `make update` on each machine.

Key options:

```yaml
language_backend: LSP          # or "JetBrains"
log_level: 20                  # 10=DEBUG 20=INFO 30=WARNING 40=ERROR
web_dashboard: true            # browser-based log viewer at http://localhost:24282
web_dashboard_open_on_launch: false  # don't auto-open browser on every start
ignored_paths:                 # gitignore-style, merged with per-project rules
  - "**/node_modules/**"
  - "**/.venv/**"
```

### Per-project config: `.serena/project.yml`

Created by `make setup-project`. Overrides global settings for that repo:

```yaml
ignored_paths:
  - "tests/fixtures/**"
```

Commit `project.yml` and `memories/` so teammates share context. Exclude caches:

```gitignore
.serena/cache/
.serena/*.log
```

---

## Keeping Serena up to date

```bash
# Pull config changes from this repo and re-run setup
make update

# Force uvx to re-download the latest Serena release
make cache-clean
```

To pin to a specific Serena version, replace the `--from` URL in `templates/cursor-mcp.json`, `templates/claude-desktop-mcp.json`, `templates/vscode-mcp-snippet.json`, and the `claude mcp add` line in `install.sh`:

```
--from git+https://github.com/oraios/serena@<commit-sha>
```

---

## Troubleshooting

**`make` not found**

```bash
xcode-select --install   # macOS
sudo apt install make    # Linux
```

**`uv` not in PATH after install**

```bash
export PATH="$HOME/.local/bin:$PATH"   # add to ~/.zshrc or ~/.bashrc
```

**Serena shows `✘ failed` in `/mcp`**

```bash
make check           # diagnose
make setup           # re-registers with correct absolute uvx path
```

The most common cause is `uvx` not being in the PATH that Claude Code uses when spawning subprocesses. `make setup` resolves and bakes in the full path automatically.

**VS Code MCP not working**

Manually copy `templates/vscode-mcp-snippet.json` to:
- macOS: `~/Library/Application Support/Code/User/mcp.json`
- Linux/WSL: `~/.config/Code/User/mcp.json`

If you see "MCP servers should no longer be configured in user settings", run `make setup` — it will migrate to the dedicated `mcp.json` and clean up `settings.json` automatically.

**Onboarding runs every time**

Serena writes memories to `.serena/memories/`. If they're missing or gitignored, onboarding re-triggers. Either commit the memories or set in `.serena/project.yml`:

```yaml
# not a real key — disable via mode flag instead:
# pass --mode no-onboarding in the MCP args
```

**Slow first start**

Expected on first run — `uvx` downloads and caches Serena. `make setup` pre-caches it.

---

## References

**Serena**
- [Serena GitHub](https://github.com/oraios/serena)
- [Serena Docs](https://oraios.github.io/serena/01-about/000_intro.html)
- [Configuration Reference](https://oraios.github.io/serena/02-usage/050_configuration.html)
- [Client Setup Guide](https://oraios.github.io/serena/02-usage/030_clients.html)
- [Language Support](https://oraios.github.io/serena/01-about/020_programming-languages.html)

**Graphify**
- [graphify.net](https://graphify.net)
- [safishamsi/graphify on GitHub](https://github.com/safishamsi/graphify)

**Backlog.md**
- [backlog.md](https://backlog.md)
- [MrLesk/Backlog.md on GitHub](https://github.com/MrLesk/Backlog.md)

**RTK**
- [rtk-ai/rtk on GitHub](https://github.com/rtk-ai/rtk)

---

## License

MIT — see [LICENSE](./LICENSE). Third-party tools (Serena, Graphify, Backlog.md, RTK, language servers) retain their own licenses; this repository only installs and wires them.
