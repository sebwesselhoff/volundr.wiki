# Agent Types

Volundr uses two delegation mechanisms: **teammates** (persistent, have Bash access, inter-agent messaging) and **subagents** (focused, single-task, limited tools).

## Teammate Types

Used in two-level hierarchy (>5 cards). Full CLI access, can claim tasks, communicate with each other.

| Type | What they do | Tools |
|------|-------------|-------|
| **Developer** | Claims cards, implements code, runs build gates | Bash, Read, Write, Edit, Glob, Grep |
| **Architect** | Reviews specs, ensures consistency across domains | Read, Glob, Grep (read-only) |
| **QA Engineer** | Writes tests, runs test suites, tracks coverage | Bash, Read, Write, Edit, Glob, Grep |
| **DevOps Engineer** | Infrastructure, CI/CD, Docker, migrations | Bash, Read, Write, Edit, Glob, Grep |
| **Designer** | UI/UX quality, component patterns, accessibility | Bash, Read, Write, Edit, Glob, Grep |
| **Reviewer** | Cross-domain code review, spotcheck after rounds | Read, Glob, Grep (read-only) |
| **Guardian** | Full codebase architecture audit at milestones | Read, Glob, Grep (read-only) |
| **Researcher** | External API research, documentation analysis | Bash, Read, WebSearch, WebFetch |

### Registry Specialist Roles (conditionally spawned)

These roles live in the agent registry and are spawned only when the work calls for them:

| Type | What they do | Tools |
|------|-------------|-------|
| **debugger** | Root-cause investigation of failures, error triage | Bash, Read, Glob, Grep |
| **performance-engineer** | Profiling, hotspot analysis, optimization | Bash, Read, Glob, Grep |
| **security-auditor** | Security review, vulnerability assessment | Bash, Read, Glob, Grep |

## Subagent Types

Used in flat hierarchy (≤5 cards) or for focused tasks. Run within parent's session, return a result.

| Type | What they do | Tools |
|------|-------------|-------|
| **Developer** | Writes files for a single card | Read, Write, Edit, Glob, Grep |
| **Tester** | Writes test files | Read, Write, Edit, Glob, Grep |
| **Content** | Documentation, READMEs | Read, Write, Edit, Glob, Grep |
| **Fixer** | Targeted bug fix from error output | Read, Write, Edit (minimal) |
| **Planner** | Focused planning output | Read, Glob, Grep |
| **Card Reviewer** | Blind quality assessment | Read, Glob, Grep (read-only) |

## Special Types

| Type | What they do |
|------|-------------|
| **Volundr** | The orchestrator itself — manages the project, spawns agents, tracks state |
| **Round Table Voice** | Blueprint stress-test debater (5 voices with different perspectives) |
| **Chaos Engine Voice** | Creative breakthrough debater (6 voices, more aggressive) |

## Native Dispatch

The agent registry (`framework/agents/registry.data.mjs`) is the single source of truth for agent roles. It **generates** the native Claude Code agent definitions at `.claude/agents/*.md` via `generate-agents.mjs`. CI runs `generate-agents.mjs --check` as a drift gate, so a hand-edit to a generated `.md` that diverges from the registry fails the build.

Dispatch a native agent directly with:

```
claude --agent <name>
```

Read-only roles — **architect**, **guardian**, **reviewer** — carry `permissionMode: plan` and omit `Write`/`Edit` from their tools. The **tools allowlist is the real read-only guardrail**: plan mode does **not** block read-only Bash, so removing `Write`/`Edit` (rather than relying on plan mode alone) is what keeps these roles from mutating the repo.

## Hierarchy Assessment

Volundr automatically decides which hierarchy to use:

- **Flat (≤5 cards):** Volundr spawns developer subagents directly. Fast, simple, no inter-agent communication.
- **Two-level (>5 cards):** Volundr spawns teammates. Developer teammates use worktree isolation. Architect and conditional specialists join the team.

## Worktree Isolation

Developer teammates work in isolated git worktrees — their own copy of the codebase. This prevents parallel agents from overwriting each other's files. After completion, branches are merged back to main in dependency order.

Burst-spawn worktree races (multiple teammates created at once contending for worktree setup) now **self-heal** via retry with exponential backoff — they are no longer a blocking issue.

## Parallelism Limits

- Max 4 developer teammates concurrent
- Max 12 teammates total
- One card at a time per teammate
- Cross-domain dependencies handled between rounds by Volundr
