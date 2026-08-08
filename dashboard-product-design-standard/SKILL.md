---
name: dashboard-product-design-standard
description: >-
  Build consistent admin dashboards and product consoles using a fixed visual
  system and mandatory shadcn/ui primitives. Use when designing, building,
  reviewing, or refactoring admin apps, ops dashboards, SaaS consoles, internal
  tools, settings, data tables, or any dense work-oriented interface.
---

# Dashboard Product Design Standard

A **locked implementation standard** for admin / dashboard software. Agents must
reproduce the same shell, tokens, and element looks every time—not invent a new
theme per page.

This skill is **prescriptive**. Prefer reading [components.md](components.md)
over improvising.

**Foundations** (tokens, type, shadcn mapping) come from the sibling skill
`dashboard-design-system`. Apply that for dashboard styling only; this skill
adds admin shell, IA, and composites.

## Non-negotiables

1. **shadcn/ui is mandatory** for all interactive primitives.
   - Install / reuse from `@/components/ui/*`.
   - Do **not** hand-roll `<button>`, `<input>`, `<select>`, modals, sheets,
     dropdowns, checkboxes, switches, tabs, or tooltips.
   - Allowed raw HTML: layout wrappers (`div`, `section`, `nav`, `header`,
     `main`, `table` structure only when wrapping shadcn `Table`), text nodes,
     links styled as text (not primary actions).
2. **Admin composites** (`AdminShell`, `AdminNav`, `AdminCard`, `AdminStat`,
   `AdminRow`, `AdminAlert`, `AdminStageBar`, `AdminStatusMark`) are required
   for admin surfaces. Build them once; reuse everywhere. Specs live in
   [components.md](components.md).
3. **Fixed visual tokens** from `dashboard-design-system`
   ([tokens.md](../dashboard-design-system/tokens.md); notes in
   [visual-system.md](visual-system.md)). Do not invent new colors, radii, or
   type scales per feature.
4. **One shell model**: left sidebar (desktop) + sheet nav (mobile) + content
   column. No top-nav-only admins, no card-dashboard marketing layouts.
5. **Consistency over novelty**: if an element already exists in the catalog,
   use it. Do not create a second “stat card” or “status pill” style.

## When to apply

Use for: ops dashboards, CMS/admin back-offices, billing admin, support desks,
developer portals, analytics consoles, settings, workflow monitors.

Do **not** use for marketing / landing pages.

## Agent workflow

When building or reviewing a dashboard surface:

1. **Apply `dashboard-design-system`** — tokens, typography, shadcn mapping.
2. **Name the primary job** — who acts, how often, what “done” means.
3. **Map IA** — destinations → nav groups; see [information-architecture.md](information-architecture.md).
4. **Install missing shadcn primitives** — `npx shadcn@latest add …` for anything
   not already in `@/components/ui`.
5. **Compose with catalog elements only** — [components.md](components.md).
6. **Wire interaction + feel** — [interaction.md](interaction.md), [engineering.md](engineering.md).
7. **Self-check** against the checklist below before shipping.

---

## Product rules (short)

| Rule | Meaning |
| --- | --- |
| Operator velocity | Optimize daily work over pretty reporting |
| Opinionated defaults | Happy path needs zero configuration |
| One way to act | Same edit / filter / navigate pattern app-wide |
| Speed is UX | Local-first / optimistic for reversible updates |
| Dense, not cramped | High info per viewport; chrome stays quiet |
| Ordinary language | Domain words; no invented jargon |

---

## Stack defaults

| Layer | Choice |
| --- | --- |
| Framework | Next.js App Router + React Server Components where possible |
| Styling | Tailwind CSS v4 + CSS variables |
| Primitives | **shadcn/ui** (`style` matching project `components.json`, typically `radix-nova` or `new-york`) |
| Icons | `lucide-react` only |
| Admin composites | `@/components/admin/*` built **on top of** shadcn |
| Forms / inputs | shadcn `Input`, `Textarea`, `Select`, `Checkbox`, `Switch`, `Label` |
| Overlays | shadcn `Dialog`, `Sheet`, `DropdownMenu`, `Popover`, `Tooltip` |
| Feedback | shadcn `Badge`, `Alert` (or `AdminAlert`), toast via project toaster if present |

If the repo has no shadcn yet: initialize with `npx shadcn@latest init`, map
tokens per [visual-system.md](visual-system.md), then add components as needed.

---

## Page recipe (every admin page)

```
AdminShell
├── aside (desktop): brand + AdminNav + footer actions (Button outline/ghost)
├── AdminMobileNav (Sheet + Button) on < lg
└── main
    ├── page header: mono kicker · h1 · optional subtitle · trailing Buttons
    └── stacked sections: AdminStat grid → AdminCard(s) → tables / lists
```

Header actions use shadcn `Button` (`size="sm"`). Primary CTA = `default`.
Secondary = `outline`. Destructive = `destructive`. Quiet = `ghost`.

Details for every piece: [components.md](components.md).

---

## Output expectations

When proposing or implementing UI, produce:

- Concrete component tree naming **shadcn** + **Admin\*** composites
- Token usage (no ad-hoc hex except inside the token file)
- Empty / error / loading states using catalog elements
- Explicit callout of any new element (must be added to the catalog, not a one-off)

Do **not** describe UI with vague adjectives (“clean”, “modern”, “minimal”).
Describe elements by catalog name.

---

## Quality checklist

```
Dashboard implementation review
- [ ] All interactive primitives are shadcn (@/components/ui/*)
- [ ] No custom Button/Input/Modal/Select implementations
- [ ] AdminShell + AdminNav used for admin routes
- [ ] Tokens only from visual-system (canvas/ink/hairline/accent/ok/err)
- [ ] Page header matches catalog (kicker · title · subtitle · actions)
- [ ] Stats use AdminStat; sections use AdminCard; KV rows use AdminRow
- [ ] Status uses AdminStatusMark or Badge — not random colored text
- [ ] Pipeline/progress uses AdminStageBar
- [ ] Alerts use AdminAlert / role="alert"
- [ ] Mobile nav is Sheet, not a second invente sidebar
- [ ] Destructive actions use Button variant="destructive" + confirm when irreversible
- [ ] Focus rings visible; icons from lucide-react
- [ ] Empty, error, and loading states designed with catalog elements
- [ ] No marketing hero, no purple glow, no decorative gradient cards
```

---

## Additional resources

- Sibling: `dashboard-design-system` — dashboard tokens, typography, shadcn, primitive look
- [components.md](components.md) — **admin element catalog (read first for shell)**
- [visual-system.md](visual-system.md) — dashboard density + shell silhouette
- [information-architecture.md](information-architecture.md) — shell & nav roles
- [interaction.md](interaction.md) — tables, selection, editing, commands
- [engineering.md](engineering.md) — optimistic UI, a11y, shadcn governance
- [decisions.md](decisions.md) — decision log template
- [examples.md](examples.md) — before/after critiques
