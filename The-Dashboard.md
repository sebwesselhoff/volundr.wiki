# The Dashboard

The dashboard runs at http://localhost:3000 and provides real-time visibility into everything Volundr does.

## Pages

### The Forge (`/forge`)
The home page. Shows at a glance:
- **Progress bar** — cards completed, quality average, velocity
- **Live feed** — real-time events as they happen
- **Stats widgets** — compliance score, active agents, cost

### Board (`/board`)
Kanban view of all cards. Columns: Backlog → In Progress → Done. Cards show dependencies, assigned persona, and quality score.

### Events (`/events`)
Chronological log of everything: agent spawns, card transitions, quality scores, milestones, errors. Filterable by type.

### Insights (`/insights`)
Two tabs:
- **Metrics** — quality trends, card velocity, token usage, compliance over time
- **Agents** — full table of every agent spawned, with type, model, card, persona, tokens, cost, duration, and live status

### Personas (`/personas`)
Browse and manage AI personas:
- **List view** — all personas with role, quality average, status
- **Detail view** — expertise radar chart, linked agents, learned skills, quality bar, history timeline
- **Forge New Persona** — create custom personas with name, role, expertise tags, traits, style
- **Override mode** — replace a built-in persona with your customized version

### Skills (`/skills`)
Extracted skills that personas have learned from completed cards. Grouped by domain with confidence levels.

### Compliance (`/compliance`)
Quality governance:
- **Enforcement gauge** — combined quality + directive health score
- **Quality heatmap** — per-card scores with self vs reviewer comparison
- **Review type badges** — S (self), R (reviewer), H (human) with tooltips
- **Directives** — active project rules

### Routing (`/routing`)
Persona routing rules and stack signal matching.

### Directives (`/directives`)
Project governance rules: active, suppressed, superseded. Steering rules generated from low-scoring cards.

### The Thing (`/thing`)
Ceremony triggers and sprint management.

## Project Switcher
Click the initials in the top-right corner to switch between projects. The entire dashboard updates to show that project's data.

## Real-Time Updates
The dashboard connects via WebSocket. Agent spawns, card transitions, and quality scores appear live without refreshing.
