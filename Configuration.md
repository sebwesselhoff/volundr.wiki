# Configuration

## Directory Structure

```
volundr/                    (the repo — framework code)
├── framework/              — system instructions, templates, quality rubric
│   ├── system-instructions.md  — Volundr's operating manual
│   ├── quality.md              — scoring rubric and build gates
│   ├── agents/                 — registry, prompts, team patterns
│   └── packs/                  — persona packs with pack.json
├── dashboard/              — the Forge dashboard (Turborepo monorepo)
│   ├── apps/web/           — Next.js frontend (port 3000)
│   ├── packages/api/       — Express API (port 3141)
│   ├── packages/db/        — Drizzle ORM + SQLite + migrations
│   ├── packages/sdk/       — TypeScript SDK client
│   └── packages/shared/    — shared types, enums, constants
├── .claude/
│   ├── hooks/              — lifecycle hooks (agent start/stop, session, etc.)
│   ├── settings.json       — Claude Code configuration
│   └── skills/             — CLI skills (vldr-doctor, vldr-pack, etc.)
├── docker-compose.yml      — production image (GHCR)
├── start.bat / start.sh    — one-click launchers
└── CLAUDE.md               — entry point for Claude Code

~/.volundr/                 (VLDR_HOME — user data, private)
├── projects/
│   ├── registry.json       — project list + active project
│   └── {project-id}/       — blueprint, constraints, reports, checkpoints
├── global/                 — cross-project lessons, patterns
└── data/                   — SQLite database (Docker volume mount)
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `VLDR_HOME` | `~/.volundr` | User data directory |
| `VLDR_DB_PATH` | `VLDR_HOME/data/the-forge.db` | SQLite database path |
| `VLDR_PROJECT_ID` | (from registry) | Active project ID |
| `VLDR_API_URL` | `http://localhost:3141` | Dashboard API URL |

## Docker

The dashboard runs in a single Docker container:

```yaml
# docker-compose.yml — pulls from GHCR
image: ghcr.io/sebwesselhoff/volundr-dashboard:latest
ports:
  - "3000:3000"   # Web UI
  - "3141:3141"   # API
volumes:
  - ~/.volundr/data:/app/data       # SQLite DB
  - ./framework/lessons:/app/seed   # Community lessons
  - ~/.claude:/root/.claude         # Agent Teams file watching
```

### Local Development Build

For development, build the image locally:

```bash
docker build -t volundr-dashboard:local -f dashboard/Dockerfile dashboard/

# Create docker-compose.local.yml (gitignored):
# name: volundr
# services:
#   dashboard:
#     image: volundr-dashboard:local

docker compose -f docker-compose.yml -f docker-compose.local.yml up -d
```

## Hooks

Hooks live in `.claude/hooks/` and fire on Claude Code lifecycle events:

| Hook | When | What it does |
|------|------|-------------|
| `session-start.js` | Session opens | Crash recovery, registers Volundr agent, injects context |
| `session-end.js` | Session closes | Completes agents, clears active project, auto-summary |
| `pre-agent-tool.js` | Before agent spawn | Captures card ID + persona ID from prompt |
| `agent-start.js` | Agent spawns | Registers in dashboard with card + persona linkage |
| `agent-stop.js` | Agent completes | Updates tokens, cost, model from transcript |
| `task-completed.js` | Task marked done | Quality gate check, auto-patches card status |
| `enforce-bash-rules.js` | Before Bash | Blocks `git add -A` and other dangerous patterns |
| `enforce-card-deps.js` | Before agent spawn | Blocks if dependency cards not done, enforces agent limit |
| `enforce-worktree-isolation.js` | Before file edits | Ensures agents stay in their worktree |
| `vldr-heartbeat.js` | On agent spawn/stop | Updates Volundr's live status on dashboard |

## Settings

`.claude/settings.json` configures Claude Code behavior:

Key settings:
- `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"` — enables Agent Teams (required)
- Hook registrations for all lifecycle events
- Permission allowlists for Bash commands

## Review Gate Levels

Set during the Discovery Interview or via dashboard:

| Level | Behavior |
|-------|----------|
| 1 | Full Autopilot — only stops for scope changes |
| 2 | Milestone Review — pauses at blueprint, first batch, domain completion |
| 3 | Card Review — shows each card before implementing |
| 4 | Pair Mode — discusses every decision |
