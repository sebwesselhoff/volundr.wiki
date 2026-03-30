# Getting Started

## Prerequisites

- **Docker Desktop** — for the dashboard container
- **Claude Code CLI** — [install from Anthropic](https://docs.anthropic.com/en/docs/claude-code)

## Quick Start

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
