# How It Works

Volundr follows a structured lifecycle for every project. You describe what you want, and it handles the rest.

## The Lifecycle

```
Phase 1: Discovery Interview
    ↓
Phase 2: Blueprint & Debate (Round Table or Chaos Engine)
    ↓
Phase 2.5: CARD-000 (infrastructure verification)
    ↓
Phase 3: Card Breakdown (dependency graph)
    ↓
Phase 4: Implementation (parallel agents)
    ↓
Phase 5: Testing & Integration
    ↓
Shutdown Protocol (session summary, lessons, checkpoint)
```

## Phase 1: Discovery Interview

Volundr asks questions one at a time in 5 sections:

1. **Vision & Scope** — what are we building, how big is it
2. **Stack & Infrastructure** — tech choices, database, credentials
3. **Design & Aesthetic** — UI vision, interaction patterns (if frontend)
4. **Workflow & Process** — review gate level, debate style, persona routing
5. **Anything else?** — catches what the questions missed

## Phase 2: Blueprint & Debate

Volundr writes a blueprint (architecture, domains, key decisions) then runs a debate:

### Round Table (stress-test)
5 voices (The Architect, The Skeptic, The Pragmatist, The User Advocate, The Operations Realist) challenge the plan. Finds risks, missing cards, wrong dependencies. Best for established patterns and known stacks.

### Chaos Engine (breakthrough)
6 voices (The Visionary, The Mad Designer, The AI Maximalist, The Idea Defender, The Constraint Hacker, The Surgical Skeptic) push ideas to their maximum. Finds creative opportunities. Best for greenfield and design-driven projects.

## Phase 3: Card Breakdown

The blueprint is split into cards — small, concrete tasks with:
- **Title and description** — what to build
- **ISC criteria** — 3-8 binary testable assertions (Ideal State Criteria)
- **Dependencies** — which cards must be done first
- **Size** — S, M, or L
- **Assigned persona** — which AI specialist builds it

## Phase 4: Implementation

### Hierarchy Assessment
- **≤5 cards (flat):** Volundr spawns developer subagents directly
- **>5 cards (two-level):** Volundr spawns developer teammates (worktree isolation) + architect + conditional specialists

### Execution Loop
1. Partition cards by domain
2. Check cross-domain dependencies
3. Spawn agents in parallel (one per domain)
4. Each agent works in an isolated git branch
5. Agent completes → build gate (tsc + production build)
6. Blind reviewer scores the card
7. If score < 5.0 → retry
8. Merge branches to main
9. Repeat until all cards done

### Persona Discovery (mandatory)
Before any card starts, Volundr:
1. Discovers personas matching the project's tech stack
2. Creates them in the DB
3. Assigns one to each card
4. Agents spawn with persona identity (affects their behavior and tracks their performance)

## Phase 5: Testing & Integration

- Full build + test suite
- Architecture Guardian audit (at milestones)
- Documentation generation
- Retrospective and lesson promotion

## Shutdown Protocol

When you say "stop" or "goodnight":
1. Commits any WIP
2. Completes all agents
3. Writes session summary
4. Self-review: quality trends, cost analysis, what worked
5. Writes lessons (project + global)
6. Creates checkpoint + git tag
7. Goes offline on the dashboard

## Autonomous Operation & Safety

The implementation loop consults a set of pure-node decision modules so it can run unattended without going off the rails:

- **Circuit breaker + loop completion** — the loop-controller trips when it sees `K` identical failure signatures and escalates, and it enforces iteration and cost guards. It emits an explicit loop-completion signal that is distinct from a single card's ISC pass, so the run knows when the whole backlog is done rather than just one card.
- **Risk gating + destructive-command safety-net** — destructive, deploy, delete, and secrets actions require human approval, backed by a Bash destructive-command safety-net and audit receipts.
- **Graceful degradation** — a card that exhausts its retries becomes `partial` rather than failed; its dependents proceed from whatever artifacts it produced, so one failure never stalls the round.
- **Runtime budget downgrade** — token-budget pressure drives an automatic model-tier downgrade with fallback chains, keeping the run within budget. (See also [[Economy Mode]].)
- **Scenario-aware routing** — the scenario-router adjusts the model tier by request shape (background, extended-thinking, long-context work).
- **Dynamic teammate reassignment** — the swarm-controller reassigns idle teammates mid-round, injects new cards, and triggers a replan when a blocker appears.
- **Boot-time reconciliation** — at boot, boot-reconcile surfaces committed-but-un-journaled work so nothing silently falls out of the project state.
- **Untrusted-memory injection defense** — all model-loaded memory (lessons, journal, session summaries, steering rules) is wrapped as untrusted data and gated by an HMAC-SHA256-signed integrity manifest; tampered or poisoned memory is withheld, never obeyed.

## Review Gate Levels

You choose how much oversight you want:

| Level | Name | Behavior |
|-------|------|----------|
| 1 | Full Autopilot | Only stops for scope changes |
| 2 | Milestone Review | Pauses at blueprint, first batch, domain completion |
| 3 | Card Review | Shows each card before implementing |
| 4 | Pair Mode | Discusses every decision |
