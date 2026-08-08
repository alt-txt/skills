# Visual system (dashboard)

**Foundations live in `dashboard-design-system`.** Use that skill for tokens,
typography, motion, and shadcn mapping. This file only adds dashboard-specific
density and shell silhouette rules.

## Inherit

Before styling a dashboard surface, apply:

1. `dashboard-design-system` → [tokens.md](../dashboard-design-system/tokens.md)
2. `dashboard-design-system` → [typography.md](../dashboard-design-system/typography.md)
3. `dashboard-design-system` → [shadcn.md](../dashboard-design-system/shadcn.md)

If those files are unavailable in the install context, use the same token values:

| Token | Hex |
| --- | --- |
| `--canvas` | `#faf9f6` |
| `--canvas-hover` | `#f3f1ec` |
| `--ink` | `#1c1b1a` |
| `--ink-2` | `#6b675f` |
| `--ink-3` | `#9c978c` |
| `--hairline` | `#e7e4dd` |
| `--accent` | `#c8451f` |
| `--ok` | `#3d7a50` |
| `--err` | `#b3382c` |

## Dashboard density

Default **comfortable-dense**:

- Rows ~36–40px clickable height
- Stats in compact `AdminStat` tiles — not marketing KPIs
- Section stack `space-y-6`; page padding `px-4 py-8` → `sm:px-6 sm:py-10` → `xl:px-10`
- Reduce chrome before shrinking type

## Shell silhouette

```
┌─ 16rem sidebar ─┬─ content max-w-6xl ─────────────────────┐
│ Brand + Admin   │ kicker                                   │
│                 │ Title                        [actions]   │
│ Monitor         │ subtitle / updated meta                  │
│  Overview       │─────────────────────────────────────────│
│  Workflows      │ [stat] [stat] [stat] [stat]              │
│ Catalog         │                                          │
│  …              │ AdminCard                                │
│                 │  rows / table / stage bars                │
│ ─────────────── │                                          │
│ View site       │                                          │
└─────────────────┴──────────────────────────────────────────┘
```

Mobile: sidebar → shadcn `Sheet`; same tokens and nav item look.

Element specs: [components.md](components.md).
