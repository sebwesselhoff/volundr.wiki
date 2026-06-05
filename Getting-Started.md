# Getting Started

## Prerequisites

- **Docker Desktop** — for the dashboard container
- **Claude Code CLI** — [install from Anthropic](https://docs.anthropic.com/en/docs/claude-code)

## Option A — Clone and run

```bash
git clone https://github.com/sebwesselhoff/volundr.git
cd volundr

# Windows
start.bat

# macOS / Linux
./start.sh
```

The launcher handles everything automatically:
1. Starts Docker Desktop if not running
2. Initializes `~/.volundr/` (VLDR_HOME) on first run
3. Pulls and starts the dashboard container
4. Waits for the API health check
5. Opens The Forge in your browser
6. Launches Claude Code with "Wake up!"

The dashboard runs at:
- **Web UI:** http://localhost:3000
- **API:** http://localhost:3141

> To start Claude manually instead: `claude` from the volundr directory, then type "Wake up!". Add `--dangerously-skip-permissions` for fully autonomous operation.

## Option B — Install as a Claude Code plugin

Volundr also ships as an installable Claude Code plugin. Add the marketplace and install:

```bash
claude plugin marketplace add sebwesselhoff/volundr
claude plugin install volundr@volundr
```

To install from a local checkout instead:

```bash
claude plugin marketplace add ./
```

After install, start a Claude Code session and say **"wake up"** — or run `/volundr:vldr-boot` directly. A plugin install has no project `CLAUDE.md` to load the "brain", so the `vldr-boot` skill is what locates and loads `framework/system-instructions.md` and runs the boot sequence.

The plugin ships the `vldr-*` skills (namespaced as `volundr:<skill>`), the lifecycle hooks (`hooks/hooks.json`, resolved via `${CLAUDE_PLUGIN_ROOT}`), and the packs. Installation is **additive / non-destructive** — a checkout's `.claude/settings.json` hooks are left untouched, and plugin hooks compose additively. The Forge dashboard still runs via Docker regardless.

> **Caveat:** do not install the plugin into the Volundr dev repo itself — the checkout's `settings.json` hooks and the plugin hooks would both fire (double-fire).

See [[Installing as a Plugin]] for the full deep dive.

## Your First Project

Once Claude Code opens, Volundr will greet you. The workflow:

1. **Tell it what to build** — "I want a REST API for managing tasks" or whatever you need
2. **Answer interview questions** — Volundr asks about stack, design, constraints (5-10 questions)
3. **Review the blueprint** — Volundr writes a plan and runs a debate panel to stress-test it
4. **Watch it build** — agents are spawned, cards progress on the dashboard
5. **Get the result** — code committed, quality scored, lessons learned

## Verify Setup

Run the doctor check:
```
/vldr-doctor
```

This verifies: Docker, dashboard health, DB, Git, Node, hooks, Agent Teams.

## Project Data

All project data lives in `~/.volundr/` (VLDR_HOME), not in the repo:
```
~/.volundr/
├── projects/           — per-project state
│   ├── registry.json   — project list + active project
│   └── {project-id}/   — blueprint, constraints, cards, reports
├── global/             — cross-project lessons and patterns
└── data/               — SQLite database (mounted into Docker)
```
