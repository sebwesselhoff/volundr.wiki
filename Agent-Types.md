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

## Hierarchy Assessment

Volundr automatically decides which hierarchy to use:

- **Flat (≤5 cards):** Volundr spawns developer subagents directly. Fast, simple, no inter-agent communication.
- **Two-level (>5 cards):** Volundr spawns teammates. Developer teammates use worktree isolation. Architect and conditional specialists join the team.

## Worktree Isolation

Developer teammates work in isolated git worktrees — their own copy of the codebase. This prevents parallel agents from overwriting each other's files. After completion, branches are merged back to main in dependency order.

## Parallelism Limits

- Max 4 developer teammates concurrent
- Max 12 teammates total
- One card at a time per teammate
- Cross-domain dependencies handled between rounds by Volundr
