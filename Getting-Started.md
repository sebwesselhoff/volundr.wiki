# Getting Started

## Prerequisites

- **Claude Code CLI** — [install from Anthropic](https://docs.anthropic.com/en/docs/claude-code)
- **Docker Desktop** — for the dashboard
- **Node.js 20+** — for builds and hooks
- **Git 2.30+** — for worktree support

## Installation

```bash
git clone https://github.com/sebwesselhoff/volundr.git
cd volundr
```

## Start the Dashboard

### Windows
```bash
start.bat
```

### macOS / Linux
```bash
./start.sh
```

This does three things:
1. Sets up `~/.volundr` (VLDR_HOME) if it doesn't exist
2. Starts the Docker container (dashboard + API)
3. Opens Claude Code in the volundr directory

The dashboard runs at:
- **Web UI:** http://localhost:3000
- **API:** http://localhost:3141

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
