---
name: dashboard-design-system
description: >-
  Apply the locked dashboard design system: CSS tokens, typography, spacing,
  radii, motion, iconography, and mandatory shadcn/ui primitives. Use when
  theming, styling, or reviewing admin dashboards, ops consoles, SaaS admin,
  or other dashboard UI—not marketing sites or non-dashboard product surfaces.
---

# Dashboard Design System

Locked design system for **dashboard / admin UI only**. Tokens, type, and
shadcn primitives for ops consoles and back-offices. Do not apply to marketing
sites, editorial pages, or non-dashboard product surfaces.

For shell, IA, and Admin\* composites, also apply
`dashboard-product-design-standard`. This skill owns **foundations + primitives**.

## Non-negotiables

1. **Dashboard scope only** — never use these tokens/patterns for landing pages
   or marketing compositions.
2. **One token file** — define colors/type/space in dashboard `globals.css`
   exactly as [tokens.md](tokens.md). No ad-hoc hex in components.
3. **shadcn/ui only** for interactive primitives — see [shadcn.md](shadcn.md).
4. **Typography roles only** — [typography.md](typography.md); no one-off sizes.
5. **Lucide icons only** — no emoji status, no mixed icon packs.
6. **Light UI** — `color-scheme: light` unless the dashboard already ships a
   full dark token set.

## Agent workflow

1. Confirm the surface is a **dashboard/admin** route—if not, stop; do not apply.
2. Read [tokens.md](tokens.md) and ensure CSS variables + Tailwind `@theme` exist.
3. Map shadcn semantic vars per [shadcn.md](shadcn.md).
4. Install missing primitives: `npx shadcn@latest add <name>`.
5. Compose with [typography.md](typography.md) + [components.md](components.md).
6. Check [do-dont.md](do-dont.md) before shipping.

## Stack

| Layer | Choice |
| --- | --- |
| CSS | Tailwind v4 + CSS variables |
| Primitives | shadcn/ui (`radix-nova` or `new-york`) |
| Icons | `lucide-react` |
| Fonts | Geist Sans + Geist Mono (no serif in dashboard chrome) |

## Quick token cheat sheet

| Role | Token | Hex |
| --- | --- | --- |
| Background | `--canvas` | `#faf9f6` |
| Hover fill | `--canvas-hover` | `#f3f1ec` |
| Text | `--ink` | `#1c1b1a` |
| Secondary text | `--ink-2` | `#6b675f` |
| Meta text | `--ink-3` | `#9c978c` |
| Border | `--hairline` | `#e7e4dd` |
| Focus / active rail | `--accent` | `#c8451f` |
| Success | `--ok` | `#3d7a50` |
| Danger | `--err` | `#b3382c` |

Primary **buttons fill ink**, not accent. Accent = focus ring + active nav rail.

## Relationship

| Skill | Owns |
| --- | --- |
| **dashboard-design-system** (this) | Dashboard tokens, type, motion, shadcn, primitive look |
| **dashboard-product-design-standard** | Admin shell, IA, Admin\* composites, ops patterns |

Apply foundations here, then compose shell/catalog from the dashboard standard.

## Resources

- [tokens.md](tokens.md) — color, space, radius, elevation, motion
- [typography.md](typography.md) — font roles and locked sizes
- [shadcn.md](shadcn.md) — init, mapping, required primitives
- [components.md](components.md) — how primitives should look in dashboards
- [do-dont.md](do-dont.md) — visual anti-patterns
