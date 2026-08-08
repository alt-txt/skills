# Agent Skills

Skills for AI coding agents (Cursor, Claude Code, Codex, and others) in the [Agent Skills](https://agentskills.io/) format.

## Skills

### dashboard-design-system

Locked **dashboard-only** foundations: cool neutral tokens, dense typography, spacing, and mandatory shadcn/ui (Linear-class density).

**Use when:** theming or styling admin dashboards / ops consoles. Do **not** use for marketing sites.

### dashboard-product-design-standard

Build Linear-class admin dashboards: compact icon+label nav, table-first pages, mandatory features (search, bulk actions, filters), Admin\* composites. Uses `dashboard-design-system` for tokens/primitives.

**Use when:** designing, building, or reviewing admin apps, ops dashboards, SaaS consoles, internal tools, data tables, or settings.

## Install

```bash
npx skills add alt-txt/skills
```

Global (all projects):

```bash
npx skills add alt-txt/skills -g
```

Specific skills / agents:

```bash
npx skills add alt-txt/skills \
  --skill dashboard-design-system \
  --skill dashboard-product-design-standard \
  -a cursor -a claude-code -a codex \
  -g -y
```

List without installing:

```bash
npx skills add alt-txt/skills --list
```

## Layout

```
dashboard-design-system/
├── SKILL.md
├── tokens.md
├── typography.md
├── shadcn.md
├── components.md
└── do-dont.md

dashboard-product-design-standard/
├── SKILL.md
├── components.md            # admin shell + composites
├── page-features.md         # mandatory features per page type
├── visual-system.md         # density + silhouette → dashboard-design-system
├── information-architecture.md
├── interaction.md
├── engineering.md
├── decisions.md
└── examples.md
```

Each skill is a folder with a `SKILL.md` entrypoint. The [skills](https://www.npmjs.com/package/skills) CLI discovers these automatically.

## License

MIT
