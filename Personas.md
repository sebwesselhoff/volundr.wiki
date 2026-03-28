# Personas

Personas are reusable identities for AI agents. They determine expertise, behavior, and how an agent approaches its work. Think of them as "which specialist should handle this card."

## The Built-in Roster

21 Viking-named specialists ship with the framework:

| ID | Name | Role | Domain |
|---|------|------|--------|
| `architect` | Týr Lawbringer | architect | System design, DDD, patterns |
| `auth-specialist` | Heimdall Watchfire | developer | OAuth2, JWT, SSO, MFA |
| `database-engineer` | Mímir Deepwell | developer | SQL, ORMs, migrations |
| `data-engineer` | Skuld Threadweaver | developer | ETL, pipelines, data mapping |
| `devops-infra` | Brokkr Forgehand | devops-engineer | Docker, CI/CD, K8s |
| `documentation-engineer` | Saga Storyteller | content | API docs, READMEs, ADRs |
| `fullstack-web` | Baldr Brightblade | developer | TypeScript, React, Node |
| `migration-engineer` | Rán Tidecaller | developer | Schema evolution |
| `security-reviewer` | Víðarr Silentward | reviewer | OWASP, XSS, audit |
| `test-engineer` | Forseti Truthseeker | qa-engineer | Jest, Playwright, coverage |
| `frontend-ui` | Iðunn Goldleaf | designer | CSS, design systems, animations |
| `api-designer` | Hermóðr Swiftmessage | developer | REST, GraphQL, contracts |
| `python-developer` | Sigyn Steadfast | developer | FastAPI, Django, scripting |
| `mobile-developer` | Sleipnir Swiftfoot | developer | React Native, Flutter |
| `cloud-serverless` | Skaði Cloudpiercer | developer | Lambda, edge, serverless |
| `performance-engineer` | Magni Irongrip | reviewer | Profiling, caching, load testing |
| `ai-ml-engineer` | Huginn Thoughtwing | developer | LLM, embeddings, PyTorch |
| `accessibility-specialist` | Höðr Allseer | reviewer | WCAG, ARIA, screen readers |
| `researcher` | Muninn Farseeker | researcher | API research, docs analysis |
| `dotnet-developer` | Eitri Runecaster | developer | C#, ASP.NET, Azure |
| `seo-growth` | Freyja Goldseeker | developer | SEO, structured data |

## Three-Tier Discovery

When a project starts, Volundr discovers which personas to use by matching the project's tech stack against persona expertise keywords:

```
Priority 1: User-created personas (source: 'user')     ← highest
Priority 2: Pack-installed personas (source: 'pack')    ← medium
Priority 3: Built-in roster (always available)          ← fallback
```

If a user persona has the same ID as a built-in, the user version wins completely. If it has a different ID but overlapping keywords, both compete on score — highest match wins.

## How Discovery Works

1. Volundr extracts tech stack signals from the project (e.g., `["react", "typescript", "postgresql"]`)
2. Each persona's expertise keywords are scored against the signals:
   - Keyword match: +3 per signal
   - Role match: +2
   - Name match: +1
3. Top-scoring personas are assigned to cards in matching domains

## Creating Custom Personas

### From the Dashboard
Go to `/personas` → click **"+ Forge New Persona"**:
- Choose **Create New** (adds alongside built-ins) or **Override Built-in** (replaces one)
- Fill in: name, role, expertise tags, traits, style, model preference
- Click **Seal Persona**

### Via Packs
Packs can include persona seeds in their `pack.json`:
```json
{
  "name": "my-pack",
  "personas": [
    {
      "id": "k8s-specialist",
      "name": "Helm Ironhelm",
      "role": "devops-engineer",
      "expertise": "kubernetes, helm, istio, k8s"
    }
  ]
}
```
When the pack is installed, these personas are created in the DB with `source: 'pack'`.

## Persona Stats

Each persona accumulates stats from their work:
- **Cards Completed** — how many cards they've built
- **Quality Average** — average reviewer score across their cards
- **Total Tokens / Cost** — resource consumption
- **Learned Skills** — extracted from successful work, grouped by domain
- **Reliability** — % of cards passing quality gate on first attempt

These feed the **Expertise Profile** radar chart on the persona detail page:

| Axis | What it measures |
|------|-----------------|
| Quality | Average reviewer score / 10 |
| Velocity | Cards completed (normalized) |
| Cost Efficiency | Inverted cost per card |
| Skills | Count of proven extracted skills |
| Reliability | % of cards passing first attempt |

## Persona Enforcement

Persona discovery is **mandatory** before implementation starts. Every card must have an `assignedPersonaId` before it can leave backlog. Every agent must be spawned with a persona. This ensures quality tracking and skill extraction work correctly.

To opt out: say "skip personas" during the Discovery Interview. This must be explicit — silent skipping is not allowed.
