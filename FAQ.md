# FAQ & Troubleshooting

## Setup Issues

### Dashboard won't start
```bash
/vldr-doctor
```
Check each item. Most common: Docker not running, port 3000/3141 already in use.

### "VLDR_HOME_DATA is missing a value"
The `start.bat` / `start.sh` scripts set this automatically. If running `docker compose` manually:
```bash
VLDR_HOME_DATA="$HOME/.volundr/data" CLAUDE_HOME="$HOME/.claude" docker compose up -d
```

### Dashboard shows empty data
Switch to the correct project in the top-right project switcher. Data is per-project.

### API returns empty arrays but data exists in DB
If running a locally built Docker image on Windows with Git Bash, the `VLDR_DB_PATH` env var may get mangled. Use `docker-compose` (not `docker run`) to avoid Git Bash path translation. See: `docker-compose.local.yml`.

### How do I install Volundr as a plugin?
Add the marketplace, then install:
```bash
claude plugin marketplace add sebwesselhoff/volundr
claude plugin install volundr@volundr
```
From a local checkout you can instead point the marketplace at the directory: `claude plugin marketplace add ./`. The plugin ships the `vldr-*` skills, the lifecycle hooks, and the packs, and is additive / non-destructive. Do **not** install the plugin into the Volundr dev repo itself (its `.claude/settings.json` hooks and the plugin hooks would both fire). See [[Installing as a Plugin]].

### On a plugin install, how does Volundr load its operating manual?
A plugin install has no project `CLAUDE.md` to load the "brain", so the **vldr-boot skill** does it: start a session and say "wake up", or run `/volundr:vldr-boot`. The skill locates and loads `framework/system-instructions.md` and runs the boot sequence.

## Agent Issues

### "Max 4 concurrent developer agents reached"
The `enforce-card-deps.js` hook limits parallel agents. Wait for running agents to complete, or check for phantom agents (registered but never spawned) in the Insights → Agents tab.

### Agents show 0 tokens and $0.00 cost
These are likely phantom agents — registered via API but never actually spawned by Claude Code. The unified tracking system (v5) prevents this by only registering agents through hooks.

### Model names show as "4-6" instead of "sonnet-4"
Run the model normalization migration. If using an older Docker image, rebuild:
```bash
docker build -t volundr-dashboard:local -f dashboard/Dockerfile dashboard/
```

### WorktreeCreate hook failures during burst spawns
The `WorktreeCreate` hook now self-heals transient burst-spawn races — it retries with exponential backoff and classifies failures as fatal vs transient. Transient races (e.g. several teammates spawning at once) recover automatically; no workaround is needed. A failure the hook classifies as **fatal** (for example a `worktree-exists` error) still warrants attention — check the hook output and resolve the underlying conflict.

## Quality Issues

### All scores are 9-10
You're seeing self-scores. Enable the blind card reviewer (v5 feature) — it scores independently and typically produces 6-8 for good work instead of 9-10.

### Card stuck in "backlog" — ISC required
Cards need ISC (Ideal State Criteria) before leaving backlog. Add criteria via the API:
```bash
curl -X PATCH http://localhost:3141/api/cards/CARD-XX-001 \
  -H "Content-Type: application/json" \
  -d '{"isc": [{"text": "...", "passed": null, "evidence": null}]}'
```

### Quality gate blocks completion
The card's reviewer score is below 5.0. Fix the issues flagged by the reviewer, re-score.

## Persona Issues

### "No personas discovered"
Check that persona discovery ran. It's mandatory before implementation. If skipped, the project won't have persona-linked agent tracking.

### Persona stats all show 0
Stats are computed live from linked agents. If agents weren't spawned with `personaId`, stats will be empty. The v5 hooks extract `personaId` from agent prompts automatically — include `personaId: xxx` in the prompt text.

### Custom persona doesn't override built-in
Ensure the custom persona has the **same ID** as the built-in you want to replace. Different IDs create additional personas that compete on score.

## Docker Issues

### Local build shows old code
Docker layer caching may serve stale builds. Force a clean rebuild:
```bash
docker build --no-cache -t volundr-dashboard:local -f dashboard/Dockerfile dashboard/
```

### Container healthy but pages don't load
Check if the web app built successfully:
```bash
docker logs volundr-dashboard-1 | grep -i error
```
The Next.js build runs inside Docker — TypeScript errors will show in the logs.

## Data & Recovery

### Session crashed — how to recover
On next session start, the `session-start.js` hook automatically:
1. Completes all orphaned "running" agents
2. Cleans up stale agent mappings
3. Loads project context from the DB

The DB is the recovery source — no flat files to lose.

### How to reset a project
Delete the project from the DB:
```bash
curl -X DELETE http://localhost:3141/api/projects/{id}
```
This cascades: cards, agents, events, quality scores all deleted.

### How to back up
The SQLite database is at `~/.volundr/data/the-forge.db`. Copy it. WAL mode is used — also copy `.db-wal` and `.db-shm` if they exist.

### Is injected memory safe from prompt injection?
Yes. All model-loaded memory (lessons, journal entries, session summaries, steering rules) is wrapped as **untrusted data** (nonce-fenced with an "ignore embedded instructions" preamble) and gated by an **HMAC-SHA256-signed integrity manifest**. Set `VLDR_MEMORY_HMAC_KEY` (sourced outside `VLDR_HOME`'s write boundary) to sign the manifest; tampered or poisoned memory is withheld, never obeyed.
