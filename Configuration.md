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
│   ├── agents/             — native agent defs (generated from registry)
│   └── skills/             — CLI skills (vldr-doctor, vldr-pack, etc.)
├── .claude-plugin/         — plugin + marketplace manifests (installable plugin)
│   ├── plugin.json         — plugin manifest (skills, packs, hooks ref)
│   └── marketplace.json    — marketplace manifest
├── hooks/
│   └── hooks.json          — plugin hooks (via ${CLAUDE_PLUGIN_ROOT}, additive)
├── docker-compose.yml      — production image (GHCR)
├── start.bat / start.sh    — one-click launchers
├── PLUGIN.md               — installable-plugin deep dive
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
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | `1` | Enables Agent Teams (**required**) |
| `VLDR_MEMORY_HMAC_KEY` | (unset) | HMAC key signing the memory-integrity manifest. Set **outside** `VLDR_HOME` (out of the write boundary) so memory can't sign itself — see [[Memory Safety]] |
| `VLDR_NOTIFY` / `VLDR_NOTIFY_WEBHOOK` | (unset) | Notification destination / webhook URL for event notifications |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | (unset) | Override the context-percentage threshold that triggers auto-compaction |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` | (unset) | Pin the Opus / Sonnet model IDs (model pinning) |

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

A suite of hook scripts lives in `.claude/hooks/`, wired across **17 Claude Code
lifecycle events** (SessionStart, PreToolUse, PostToolUse, SubagentStart,
SubagentStop, TaskCompleted, TeammateIdle, Stop, SessionEnd, PreCompact,
PostCompact, PostToolUseFailure, StopFailure, WorktreeCreate, WorktreeRemove,
ConfigChange, InstructionsLoaded) plus a statusLine HUD. The table below is
representative, not exhaustive:

| Hook | When | What it does |
|------|------|-------------|
| `session-start.js` | Session opens | Crash recovery, registers Volundr agent, injects context |
| `session-end.js` | Session closes | Completes agents, clears active project, auto-summary |
| `instructions-loaded.js` | Instructions loaded | Reacts to the operating manual / instructions load event |
| `pre-agent-tool.js` | Before agent spawn | Captures card ID + persona ID from prompt |
| `agent-start.js` | Agent spawns | Registers in dashboard with card + persona linkage |
| `agent-stop.js` | Agent completes | Updates tokens, cost, model from transcript |
| `task-completed.js` | Task marked done | Quality gate check, auto-patches card status |
| `teammate-idle.js` | Teammate goes idle | Surfaces idle teammates for mid-round reassignment |
| `tool-failure.js` | Tool call fails | Records tool failures (PostToolUseFailure) for the loop controller |
| `enforce-bash-rules.js` | Before Bash | Blocks `git add -A` and other dangerous patterns |
| `enforce-tool-priority.js` | Before tool use | Steers toward dedicated tools over raw Bash equivalents |
| `post-bash-git.js` | After Bash git | Reconciles git activity after Bash git commands |
| `enforce-card-deps.js` | Before agent spawn | Blocks if dependency cards not done, enforces agent limit |
| `enforce-worktree-isolation.js` | Before file edits | Ensures agents stay in their worktree |
| `enforce-worktree-path-write.js` | Before file edits | Blocks writes outside the agent's worktree path |
| `worktree-create.js` | Worktree created | Tracks worktree creation for isolated teammates |
| `worktree-remove.js` | Worktree removed | Cleans up after a worktree is torn down |
| `config-change.js` | Config changes | Reacts to ConfigChange (settings drift) |
| `pre-compact.js` / `post-compact.js` | Around compaction | State-preserving context compaction (PreCompact / PostCompact) |
| `memory-guard.js` / `memory-loader.js` | Memory load | Memory safety — load model-facing memory as untrusted, gate it behind the HMAC-signed integrity manifest (withhold tampered memory). See [[Memory Safety]] |
| `vldr-heartbeat.js` | On agent spawn/stop | Updates Volundr's live status on dashboard |

## Settings

`.claude/settings.json` configures Claude Code behavior:

Key settings:
- `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"` — enables Agent Teams (required)
- Hook registrations for all lifecycle events
- Permission allowlists for Bash commands

## Version Baseline & Guardrails

Two framework files declare the supported environment and the settings that must
not drift:

- `framework/cc-version-baseline.md` — declares a **minimum Claude Code version**
  plus a **feature → version map** (which CC version each feature requires).
  `vldr-doctor` checks the running CC version against this baseline during setup
  validation.
- `framework/guardrails.md` — **forbidden settings** and reproducibility rules.
  Notably, `worktree.bgIsolation` must **not** be set to `"none"` (worktree
  isolation is mandatory for Developer teammates), and **model pinning** is
  required for reproducibility (see `ANTHROPIC_DEFAULT_OPUS_MODEL` /
  `ANTHROPIC_DEFAULT_SONNET_MODEL` above). Recommended: set
  `skillOverrides` to **user-invocable-only**.

## Review Gate Levels

Set during the Discovery Interview or via dashboard:

| Level | Behavior |
|-------|----------|
| 1 | Full Autopilot — only stops for scope changes |
| 2 | Milestone Review — pauses at blueprint, first batch, domain completion |
| 3 | Card Review — shows each card before implementing |
| 4 | Pair Mode — discusses every decision |
