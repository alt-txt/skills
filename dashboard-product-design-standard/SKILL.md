---
name: dashboard-product-design-standard
description: >-
  Build Linear-class admin dashboards with compact hierarchy, dense tables,
  icon+label nav, and mandatory shadcn/ui. Use when designing, building, or
  reviewing admin apps, ops dashboards, SaaS consoles, internal tools, or
  settings—not marketing pages.
---

# Dashboard Product Design Standard

Locked standard for admin/dashboard software. Target **Linear-class density and
hierarchy**: compact sidebar, quiet chrome, table-first pages.

Read [components.md](components.md) before inventing layout.  
Foundations: sibling skill `dashboard-design-system`.

## Non-negotiables

1. **shadcn/ui** for all interactive primitives (`@/components/ui/*`).
2. **Nav = icon + short label only** — never a description line under each item.
3. **Compact page header** — title `text-lg`/`text-xl`; optional one-line
   description; one primary button.
4. **Table-first** — do not wrap the main list in a large padded card.
5. **Row actions in `DropdownMenu`** — no always-visible Delete buttons.
6. **Tokens** from `dashboard-design-system` — cool neutrals, not warm cream/orange brochure.
7. **Admin composites** from [components.md](components.md).

## When to apply

Ops dashboards, CMS/admin, billing admin, support, developer portals, settings,
workflow monitors.

Do **not** use for marketing / landing pages.

## Agent workflow

1. Apply `dashboard-design-system` tokens + type + shadcn mapping.
2. Rebuild shell/nav per [components.md](components.md) (reject verbose nav).
3. Map IA by **operator frequency** — [information-architecture.md](information-architecture.md).
4. Page recipe: compact header → optional toolbar → flush `Table`.
5. Interaction/feel — [interaction.md](interaction.md), [engineering.md](engineering.md).
6. Pass the checklist below (especially anti-patterns).

## Product rules

| Rule | Meaning |
| --- | --- |
| Hierarchy | Daily work top-left in nav; settings demoted |
| Density | Table owns the viewport |
| Quiet chrome | Sidebar and header take little vertical space |
| One primary action | Header CTA; row verbs in menus |
| Speed | Optimistic / local-first where safe |
| shadcn | No hand-rolled controls |

## Stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js App Router |
| Styling | Tailwind v4 + CSS variables |
| Primitives | shadcn/ui |
| Icons | lucide-react |
| Composites | `@/components/admin/*` |

## Page recipe

```
AdminShell
├── sidebar: brand (h-12) · AdminNav (icon+label) · footer
└── main
    ├── header: title (+ 1-line desc) · primary Button
    ├── optional toolbar: Input search · filters
    └── Table (flush) | or settings AdminCards
```

## Quality checklist

```
- [ ] Nav items are icon + label only (no subtitles)
- [ ] Nav ordered by daily importance; settings last
- [ ] Page title ≤ text-xl; no brochure subtitle block
- [ ] Main list/table not wrapped in a big card
- [ ] Row actions via DropdownMenu (⋯)
- [ ] Cool neutral tokens (not cream + orange rail)
- [ ] All controls are shadcn
- [ ] Squint test: data surface dominates, not chrome
- [ ] Empty/error states quiet and useful
```

## Resources

- [components.md](components.md) — **read first**
- `dashboard-design-system` — tokens, type, shadcn
- [visual-system.md](visual-system.md) — density + silhouette
- [information-architecture.md](information-architecture.md)
- [interaction.md](interaction.md)
- [engineering.md](engineering.md)
- [examples.md](examples.md) — includes failed-output critique
- [decisions.md](decisions.md)
