---
name: dashboard-product-design-standard
description: >-
  Design exceptional dashboard-oriented software using timeless product, UX, IA,
  interaction, visual, and engineering standards. Use when designing, reviewing,
  refactoring, or specifying admin apps, productivity tools, internal tools,
  SaaS consoles, data tables, command palettes, settings, or any dense
  work-oriented interface where speed, focus, and opinionated workflows matter.
---

# Dashboard Product Design Standard

A durable standard for building dashboard-oriented software: tools people live in for hours, where latency, clarity, and constrained workflows compound into trust.

This skill teaches **principles and decision frameworks**, not a brand, theme, or competitor replica. Do not copy colors, typography, logos, or marketing voice from any specific product.

## When to apply

Use for: issue trackers, CRMs, analytics consoles, ops dashboards, billing admin, CMS back-offices, developer portals, support desks, and similar **work surfaces**.

Do not use as a landing-page or marketing-site skill. Marketing composition rules differ.

## Agent workflow

When designing or reviewing a dashboard surface:

1. **Name the primary job** — one sentence: who acts, how often, what “done” means.
2. **Choose opinions** — encode a default workflow; refuse blank-canvas configuration unless the domain truly requires it.
3. **Design the shell** — sidebar / header / content roles; see [information-architecture.md](information-architecture.md).
4. **Specify interactions** — keyboard path, pointer path, command entry, selection, editing; see [interaction.md](interaction.md).
5. **Set visual rules** — density, hierarchy, elevation, rhythm; see [visual-system.md](visual-system.md). Do not invent decorative chrome.
6. **Engineer for feel** — optimistic updates, focus management, loading policy; see [engineering.md](engineering.md).
7. **Document decisions** — for each significant pattern, record rationale and trade-offs using [decisions.md](decisions.md).
8. **Review against the checklist** at the end of this file.

---

## Product philosophy

### Build for the people who do the work

Optimize daily operator velocity over perfect reporting. Reporting is secondary; uninterrupted execution is primary.

### Purpose-built beats infinitely flexible

Flexible tools force every team to invent and maintain a workflow. Opinionated tools absorb that maintenance. Form strong opinions on **atomic units** (records, states, labels, ownership). Stay flexible on **org shape** (teams, projects, naming of higher constructs).

### Defaults are the product

Most users never customize. A weak default is a product failure. Configuration is an escape hatch for edge cases, not the design surface.

### Simplicity that scales

Start simple enough for a new team on day one. Grow power through progressive disclosure, saved views, and automation—not through a settings cathedral on first run.

### Focus is a feature

Every competing affordance taxes attention. Prefer fewer modes, fewer concepts, and automated busywork (archive stale items, roll unfinished work forward, triage inbound separately from active work).

### Speed is UX

Sub-perceptible response (~100ms cause-and-effect) is part of quality. Waiting is an interruption. Design as if every spinner is a bug unless the network truly must block.

### Consistency over local cleverness

One way to edit, one way to filter, one way to navigate. Local “clever” variants multiply cognitive load across the app.

### Constrain features intentionally

Saying no preserves coherence. If a capability matters, make it first-class. Do not outsource core workflow to plugins or ad-hoc custom fields that fragment the model.

### Clarity of language

Use ordinary words users already know. Invented jargon forces translation tax. Name entities after the domain, not after the framework.

---

## UX philosophy

| Concern | Standard |
| --- | --- |
| Latency | UI reacts from local state first; sync reconciles later |
| Flow | Keep users in context; peek/preview before navigate; split views for review queues |
| Cognitive load | Show only level-appropriate metadata; symbols over repeated labels |
| Progressive disclosure | Lists → peek → full record → rare advanced panels |
| Contextual UI | Actions depend on selection and focus; don’t globalize everything |
| Keyboard-first | Every frequent action has a mnemonic path; pointer remains fully capable |
| Discoverability | Command palette teaches shortcuts; menus show accelerators |
| Density | High information per viewport without chrome clutter |
| Editing | Prefer inline / contextual edit over modal forms for property changes |
| Interruptions | Avoid blocking dialogs for routine edits; reserve modals for irreversible or multi-step rare flows |

---

## Hard rules

1. **One primary navigation model** — do not mix three competing nav paradigms.
2. **Command palette is mandatory** for apps with >15 frequent actions or deep object graphs.
3. **Optimistic UI by default** for reversible property updates; rollback on failure.
4. **No configuration required** to complete the core happy path.
5. **Keyboard and pointer parity** — neither path is a second-class citizen.
6. **Preserve list context** when inspecting a record (peek, split, or slide-over)—full-page navigation is for deep work, not triage.
7. **Bulk operations** use the same verbs as single-item operations.
8. **Do not copy** external brand colors, typefaces, icon sets, marketing voice, or screenshot layouts. If removing the logo would still make the UI recognizable as another product’s clone, redesign from principles.
9. **Accessibility is not optional** — focus order, focus traps, contrast themes (including a high-contrast generation path), and announced selection are part of the interaction model.
10. **Pay design debt in sweeps** when the product surface has drifted; incremental UI patches that never rebalance hierarchy create disjointed products.
11. **Shortcut help is in-product** — `?` or equivalent lists shortcuts; accelerators appear beside menu/palette actions.
12. **Ship a public cadence of user-visible change** (changelog) as part of product quality culture—not as an afterthought dump of tickets.

---

## Output expectations

When proposing UI or reviewing designs, produce:

- **Job statement** and **opinionated workflow** (what is default, what is forbidden)
- **IA diagram** (sidebar / header / content / panels)
- **Interaction map** (keyboard, pointer, command, selection)
- **Decision log** entries for non-obvious choices (template in [decisions.md](decisions.md))
- **Engineering notes** for latency, optimistic updates, and focus
- **Anti-patterns called out** explicitly

Prefer concrete layouts and component choices over abstract adjectives (“clean”, “modern”).

---

## Quality checklist

Copy and fill when shipping a surface:

```
Dashboard design review
- [ ] Primary job is obvious within 3 seconds
- [ ] Happy path needs zero configuration
- [ ] Atomic model is opinionated; org structure is flexible enough
- [ ] Sidebar = destinations; header = view controls; panels = metadata
- [ ] Command palette covers search + actions
- [ ] Frequent actions have mnemonic shortcuts; accelerators shown in UI
- [ ] List density shows identity + 2–4 critical properties; rest on demand
- [ ] Inspect-without-leave (peek/split/drawer) exists for triage flows
- [ ] Inline/contextual edit for properties; modals only when justified
- [ ] Selection model supports highlight, multi-select, bulk same-verbs
- [ ] Optimistic updates for reversible mutations; clear failure recovery
- [ ] Focus traps correct for overlays; Esc dismisses predictably
- [ ] Loading: prefer stale-while-revalidate / local-first over spinners
- [ ] Motion ≤ ~150ms for microfeedback; GPU-friendly; never blocks input
- [ ] Contrast and keyboard paths verified; no hover-only essential actions
- [ ] Deep links encode view + filters + entity
- [ ] Empty, error, offline, and conflict states designed
- [ ] No decorative cards/chrome that don’t aid the job
```

---

## Additional resources

- [information-architecture.md](information-architecture.md) — nav, hierarchy, search, filters, deep links
- [interaction.md](interaction.md) — tables, overlays, selection, commands, editing
- [visual-system.md](visual-system.md) — spacing, type roles, density, elevation, rhythm
- [engineering.md](engineering.md) — performance, optimistic UI, a11y, system governance
- [decisions.md](decisions.md) — decision templates and generalized product decisions
- [examples.md](examples.md) — before/after critiques for common dashboard failures
