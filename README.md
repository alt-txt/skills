# Agent Skills

Skills for AI coding agents (Cursor, Claude Code, Codex, and others) in the [Agent Skills](https://agentskills.io/) format.

## Skills

### dashboard-product-design-standard

Design exceptional dashboard-oriented software: product philosophy, information architecture, interaction patterns, visual system rules, engineering for feel, and decision trade-offs.

**Use when:** designing or reviewing admin apps, productivity tools, SaaS consoles, internal tools, data tables, command palettes, settings, or any dense work-oriented interface.

## Install

```bash
npx skills add sleimanx2/agent-skills
```

Global (all projects):

```bash
npx skills add sleimanx2/agent-skills -g
```

Specific skill / agents:

```bash
npx skills add sleimanx2/agent-skills \
  --skill dashboard-product-design-standard \
  -a cursor -a claude-code -a codex \
  -g -y
```

List without installing:

```bash
npx skills add sleimanx2/agent-skills --list
```

## Layout

```
dashboard-product-design-standard/
├── SKILL.md
├── information-architecture.md
├── interaction.md
├── visual-system.md
├── engineering.md
├── decisions.md
└── examples.md
```

Each skill is a folder with a `SKILL.md` entrypoint. The [skills](https://www.npmjs.com/package/skills) CLI discovers these automatically.

## License

MIT
