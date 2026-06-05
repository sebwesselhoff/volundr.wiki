# Packs

Packs are bundles of agent configurations — persona seeds, prompt templates, and agent type definitions. They make Volundr extensible without editing framework code.

## Built-in Packs

| Pack | Description | Personas | Always Loaded |
|------|-------------|----------|---------------|
| `azure` | Azure deployment, infra, AI, diagnostics | (no personas) | No |
| `core` | Developer, architect, reviewer | Baldr, Týr, Hermóðr, Saga | Yes |
| `frontend` | Design, accessibility, SEO | Iðunn, Höðr, Freyja | No |
| `infrastructure` | DevOps, cloud, migrations | Brokkr, Skaði, Rán | No |
| `security` | Security review, auth | Víðarr, Heimdall | No |
| `testing` | QA, performance | Forseti, Magni | No |
| `research` | API research, data engineering | Muninn, Skuld, Mímir | No |
| `languages` | Python, .NET, mobile, AI/ML | Sigyn, Eitri, Sleipnir, Huginn | No |
| `roundtable` | Blueprint debate voices | (no personas) | No |
| `quality` | Guardian, fixer | (no personas) | Yes |

## Validated Pack Index

A validated index — `framework/packs/index.json` (validated against `framework/packs/index.schema.json`) — tracks every pack and skill with provenance. `garden-lint` (`scripts/garden-lint.mjs`, run in CI) gates index drift and prompt size caps, so the index stays in sync with what ships and prompts cannot silently grow past their limits.

## Pack Structure

```
framework/packs/{name}/
├── pack.json           — metadata, agent types, signals, persona seeds
└── prompts/            — agent prompt templates (.md files)
    ├── developer.md
    └── architect-teammate.md
```

## pack.json Schema

```json
{
  "name": "my-pack",
  "version": "1.0.0",
  "description": "What this pack provides",
  "alwaysLoad": false,
  "agentTypes": ["developer"],
  "signals": ["react", "typescript"],
  "personas": [
    {
      "id": "my-specialist",
      "name": "Custom Name",
      "role": "developer",
      "expertise": "keyword1, keyword2, keyword3",
      "style": "Optional personality description",
      "modelPreference": "sonnet-4"
    }
  ]
}
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Pack identifier |
| `version` | string | yes | Semver version |
| `description` | string | yes | Human-readable description |
| `alwaysLoad` | boolean | no | If true, loaded for every project |
| `agentTypes` | string[] | yes | Agent types this pack provides |
| `signals` | string[] | yes | Tech stack keywords that trigger this pack |
| `personas` | array | no | Persona seeds to install (see below) |

### Persona Seed Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | Unique persona ID (kebab-case) |
| `name` | string | yes | Display name |
| `role` | string | yes | Agent role (developer, architect, etc.) |
| `expertise` | string | yes | Comma-separated expertise keywords |
| `style` | string | no | Personality / approach description |
| `modelPreference` | string | no | Preferred model (opus-4, sonnet-4, haiku-4) |

## Installing a Pack

Packs are installed per-project via the API:

```bash
curl -X POST http://localhost:3141/api/packs/install \
  -H "Content-Type: application/json" \
  -d '{
    "projectId": "my-project",
    "manifest": { ... pack.json contents ... },
    "personas": [ ... persona seeds ... ]
  }'
```

Or via the Volundr CLI skill:
```
/vldr-pack install infrastructure
```

`/vldr-pack` also lists and inspects packs (not just install). On install it reloads skills, so newly added skills work immediately without restarting the session.

When a pack is installed:
1. Persona seeds are created in the DB with `source: 'pack'`
2. An installation event is logged
3. The personas become available for discovery

## Creating Your Own Pack

1. Create a directory: `framework/packs/my-pack/`
2. Write `pack.json` with your metadata and persona seeds
3. Add prompt templates in `prompts/` if needed
4. Install it via the API or CLI

Personas from your pack will appear in the three-tier discovery system at priority 2 (below user-created, above built-in).
