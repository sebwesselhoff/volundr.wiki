# Installing as a Plugin

Volundr ships as an installable Claude Code **plugin** in addition to the clone-and-run dev-repo form (see [[Getting Started]]). The plugin is the **agent side** of Volundr — it does not replace The Forge dashboard, which still runs via Docker.

## What the plugin provides

- **11 `vldr-*` skills** — `vldr-boot`, `vldr-doctor`, `vldr-journal`, `vldr-shutdown`, `vldr-pack`, `vldr-verify`, `vldr-route`, `vldr-economy`, `vldr-directive`, `vldr-status`, `vldr-compact`. When installed, they are namespaced as `volundr:<skill>` (e.g. `/volundr:vldr-boot`).
- **Lifecycle hooks** — registered via `hooks/hooks.json`, which points at the hook scripts through `${CLAUDE_PLUGIN_ROOT}` so an installed copy self-locates them.
- **The 10 packs** — `azure`, `core` (alwaysLoad), `frontend`, `infrastructure`, `languages`, `quality` (alwaysLoad), `research`, `roundtable`, `security`, `testing`. They travel with the plugin as bundled repo files and are resolved by the skills/SDK relative to the plugin root.

## Install

From the published marketplace:

```bash
claude plugin marketplace add sebwesselhoff/volundr
claude plugin install volundr@volundr          # plugin@marketplace
```

From a local checkout instead:

```bash
claude plugin marketplace add ./
claude plugin install volundr@volundr
```

## Update

```bash
claude plugin marketplace update volundr
claude plugin update volundr
```

Restart the session to apply hook/MCP changes.

## Boot after install

After installing, start a session and either say **"wake up"** or run:

```
/volundr:vldr-boot
```

**Why this step matters:** a plugin install has **no project `CLAUDE.md`** to point Claude Code at the orchestration brain. The `vldr-boot` skill is what loads it — it locates and reads `framework/system-instructions.md` (via `${CLAUDE_PLUGIN_ROOT}`) and runs the boot sequence. This mirrors the dev-repo UX, where you also type "Wake up!".

## Additive and non-destructive by design

The plugin is **purely additive**. It layers on top of an existing checkout without modifying `.claude/settings.json` — the dev repo's hooks keep loading from `settings.json` via `${CLAUDE_PROJECT_DIR}`, and the plugin's hooks compose additively via `${CLAUDE_PLUGIN_ROOT}`. A checkout keeps working exactly as before.

> **Do NOT install the plugin into the Volundr dev repo itself.** Plugin hooks and `settings.json` hooks both fire, so installing the plugin in the dev checkout would **double-fire** every hook. Use the dev repo *or* the installed plugin for a given project — never both.

## Why agents stay in `.claude/agents`

Volundr's native agent definitions are **not** shipped inside the plugin's `agents/` field. Claude Code **strips `permissionMode`, `mcpServers`, and `hooks` from plugin subagents** for security. Volundr's read-only roles (`architect`/`guardian`/`reviewer`) depend on `permissionMode: plan`, and the researcher role depends on pack `mcpServers` — shipping them as plugin agents would silently drop those. The native defs therefore stay generated into project-scope `.claude/agents/`.

## Plugin files and validation

The plugin manifests are:

- `.claude-plugin/plugin.json` — the plugin manifest (name `volundr`)
- `.claude-plugin/marketplace.json` — the self-marketplace listing the plugin with `source: "./"`
- `hooks/hooks.json` — plugin hook registration via `${CLAUDE_PLUGIN_ROOT}`

A dependency-free Node validator, `framework/plugin/validate-plugin.mjs`, runs in CI (GitHub runners do not ship the `claude` CLI). It checks the manifests are valid JSON, the plugin name is kebab-case, every component path exists, the marketplace self-entry agrees with `plugin.json`, and that every `${CLAUDE_PLUGIN_ROOT}` hook-script reference resolves to a real file.

## The dashboard still runs via Docker

The plugin distributes the agent side only. The Forge dashboard (Next.js + Express + SQLite) still runs in Docker regardless of how Volundr's agents are installed — see [[Getting Started]] for launching it and [[Configuration]] for env vars and the Docker setup.

## Deep dive

For the full design rationale, scope decisions, and verification status, see `PLUGIN.md` in the repo root.
