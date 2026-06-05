# Volundr

**Autonomous agent orchestration for Claude Code.**

Volundr is an AI engineering lead that runs inside Claude Code. You describe what you want built — Volundr interviews you, draws up a plan, assembles a team of AI agents, manages their work, tracks quality, learns from mistakes, and delivers the result.

## What It Does

- **Discovery Interview** — asks smart questions about your project before writing a line of code
- **Blueprint & Debate** — creates a project plan and stress-tests it with AI voices (Round Table or Chaos Engine)
- **Card Breakdown** — splits the work into dependency-tracked cards with acceptance criteria
- **Parallel Execution** — spawns developer agents that work simultaneously in isolated branches
- **Quality Scoring** — every card gets a blind review by an independent reviewer agent
- **Persona System** — agents have identities that learn and improve over time
- **Live Dashboard** — real-time visibility into agents, cards, quality, and costs
- **Installable Plugin** — add Volundr to any Claude Code session via the plugin marketplace
- **Safe Autonomy** — circuit breakers, risk-gating, graceful degradation, and signed-memory injection defense for unattended runs

## Quick Links

- [[Getting Started]] — install and run your first project
- [[How It Works]] — the full lifecycle explained
- [[The Dashboard]] — what each page shows
- [[Personas]] — the 21 built-in Viking specialists
- [[Quality System]] — how scoring and reviews work
- [[Installing as a Plugin]] — add Volundr to any project as a Claude Code plugin

## Tech Stack

- **Runtime:** Claude Code CLI (requires Anthropic account)
- **Dashboard:** Next.js + Express API + SQLite, runs in Docker
- **Language:** TypeScript throughout
- **State:** Dashboard DB is the single source of truth
