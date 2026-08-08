# Tokens (dashboard only)

Source of truth for **dashboard / admin UI**. Copy into the dashboard app’s
`globals.css` and expose to Tailwind via `@theme inline`. Do not use for
marketing or non-dashboard surfaces.

## Color

```css
:root {
  --canvas: #faf9f6;
  --canvas-hover: #f3f1ec;
  --ink: #1c1b1a;
  --ink-2: #6b675f;
  --ink-3: #9c978c;
  --hairline: #e7e4dd;
  --accent: #c8451f;
  --accent-text: #a93a1a;
  --ok: #3d7a50;
  --err: #b3382c;
  --radius: 0.5rem;
  color-scheme: light;
}
```

### Semantic roles

| Role | Token | Use |
| --- | --- | --- |
| Base background | `canvas` | `html`/`body`, app shell |
| Elevated / card | `canvas` | Same as base — flat system; separate with hairline |
| Hover / muted | `canvas-hover` | Row hover, muted fills, secondary button hover |
| Primary text | `ink` | Body, titles, primary button fill |
| Secondary text | `ink-2` | Supporting copy, inactive nav |
| Tertiary / meta | `ink-3` | Kickers, timestamps, placeholders |
| Border | `hairline` | Dividers, input borders, card outlines |
| Focus / signal | `accent` | Focus ring, active nav rail — **not** primary button fill |
| Accent text | `accent-text` | Rare text link emphasis on accent |
| Success | `ok` | Live/healthy status |
| Danger | `err` | Errors, destructive, alert borders |

### Rules

- Never use raw hex in TSX/components—only token utilities.
- Do not introduce a second gray scale.
- Status color never alone: pair with text or a status dot.
- Dashboard accent may be swapped **only** if the whole dashboard theme
  replaces `--accent` / `--accent-text` globally—not per page.

## Tailwind `@theme` bridge

```css
@theme inline {
  --color-canvas: var(--canvas);
  --color-canvas-hover: var(--canvas-hover);
  --color-ink: var(--ink);
  --color-ink-2: var(--ink-2);
  --color-ink-3: var(--ink-3);
  --color-hairline: var(--hairline);
  --color-accent: var(--accent);
  --color-accent-text: var(--accent-text);
  --color-ok: var(--ok);
  --color-err: var(--err);

  --color-background: var(--canvas);
  --color-foreground: var(--ink);
  --color-card: var(--canvas);
  --color-card-foreground: var(--ink);
  --color-popover: var(--canvas);
  --color-popover-foreground: var(--ink);
  --color-primary: var(--ink);
  --color-primary-foreground: var(--canvas);
  --color-secondary: var(--canvas-hover);
  --color-secondary-foreground: var(--ink);
  --color-muted: var(--canvas-hover);
  --color-muted-foreground: var(--ink-2);
  --color-destructive: var(--err);
  --color-border: var(--hairline);
  --color-input: var(--hairline);
  --color-ring: var(--accent);

  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;

  --ease-placard: cubic-bezier(0.2, 0, 0, 1);
  --duration-micro: 120ms;
  --duration-standard: 200ms;
  --duration-choreography: 350ms;
}
```

Also keep shadcn `:root` aliases (`--background`, `--primary`, …) pointing at the
same tokens — see [shadcn.md](shadcn.md).

## Spacing

4px base scale only: `2, 4, 8, 12, 16, 24, 32, 48`.

| Use | Value |
| --- | --- |
| Icon gap in button | 4–6px |
| Inline meta gap | 8px |
| Control padding Y | 8–10px |
| Card padding | 16–24px (`p-4` / `p-5` / `p-6`) |
| Section stack | 24px (`space-y-6`) |
| Page padding | 16→24→40px responsive |

Pack related items; separate unrelated groups with the next step—not extra borders.

## Radius

| Token | Value | Use |
| --- | --- | --- |
| `radius-sm` | 6px | Inputs, tight chips |
| `radius-md` | 8px | Buttons, nav items, alerts |
| `radius-lg` | 12px | Cards, dialogs, sheets |

No `rounded-full` on buttons or nav items. Status dots may be circles (`size-1.5`).

## Elevation

Flat dashboard UI:

| Level | Treatment |
| --- | --- |
| Base | `bg-canvas` |
| Region | `border border-hairline` |
| Overlay | default shadcn Dialog/Sheet shadow only |

No multi-layer card shadows. No glow. No glassmorphism.

## Motion

| Token | Value |
| --- | --- |
| `--ease-placard` | `cubic-bezier(0.2, 0, 0, 1)` |
| `--duration-micro` | `120ms` |
| `--duration-standard` | `200ms` |
| `--duration-choreography` | `350ms` |

Rules:

- Animate **opacity / transform** only (occasional color).
- Never animate width/height/top/left/margin.
- Microfeedback ≤120ms; overlays ~200ms; choreography ≤350ms.
- Honor `prefers-reduced-motion` (cut to instant/opacity).

## Focus

```css
:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}
```

shadcn controls also use `ring` → `--accent`. Keep both aligned.

## Base element defaults

```css
html {
  background: var(--canvas);
  color: var(--ink);
  color-scheme: light;
}
body {
  margin: 0;
  min-width: 320px;
  background: var(--canvas);
  color: var(--ink);
  font-family: var(--font-sans);
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
}
```
