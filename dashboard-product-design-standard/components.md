# Element catalog + shadcn mapping

**Rule:** If it is interactive, it is shadcn (or an Admin composite built on shadcn).
Do not invent a parallel look.

Install missing primitives:

```bash
npx shadcn@latest add button input textarea select checkbox switch label
npx shadcn@latest add dialog sheet dropdown-menu popover tooltip
npx shadcn@latest add table tabs badge separator scroll-area alert card
```

Map project CSS variables so shadcn semantic tokens (`background`, `primary`,
`border`, `destructive`, `ring`, …) resolve to the dashboard tokens in
[visual-system.md](visual-system.md).

---

## 1. Primitives → shadcn (mandatory)

| Need | Use | Do not use |
| --- | --- | --- |
| Action | `Button` | `<button className="…">` |
| Text field | `Input` | bare `<input>` |
| Multiline | `Textarea` | bare `<textarea>` |
| Select / enum | `Select` | bare `<select>` or custom listbox |
| On/off | `Switch` | custom toggle |
| Boolean | `Checkbox` | custom box |
| Field label | `Label` | `<span>` pretending to be a label |
| Modal | `Dialog` | custom overlay `div` |
| Drawer / mobile nav | `Sheet` | custom slide-over |
| Menu | `DropdownMenu` | absolute-positioned DIY menu |
| Hover hint | `Tooltip` | `title=` for essential UI |
| Anchored panel | `Popover` | DIY absolute panel |
| Tabs | `Tabs` | button row faking tabs |
| Data grid | `Table` | unstyled `<table>` without shared classes |
| Chip / count | `Badge` | random rounded pill `span` |
| Divider | `Separator` | inconsistent `border-t` one-offs (region rules OK) |
| Scroll region | `ScrollArea` | when a pane must scroll independently |
| Icons | `lucide-react` | emoji, random icon packs |

### Button variants (locked)

| Intent | `variant` | `size` | Notes |
| --- | --- | --- | --- |
| Primary page CTA | `default` | `sm` | Ink fill, canvas text |
| Secondary | `outline` | `sm` | Hairline border |
| Quiet | `ghost` | `sm` | Header/toolbar |
| Dangerous | `destructive` | `sm` | Cancel run, delete |
| Icon-only | `outline` or `ghost` | `icon` | Always `aria-label` |
| Admin mono CTA | `default` | `sm` + `font-mono text-[11px] uppercase tracking-[0.08em]` | Optional for ops actions |

Admin toolbar buttons are **`size="sm"`**. Do not mix `lg` in admin chrome.

### Input look (locked)

Shared admin field class (apply via `className` on shadcn `Input` / `Textarea`):

```
w-full font-mono text-sm text-ink bg-canvas border border-hairline rounded-md
px-3 py-2.5 outline-none
focus-visible:border-ink focus-visible:ring-2 focus-visible:ring-accent
placeholder:text-ink-3
```

Select triggers use the same border/radius/focus language.

---

## 2. Shell

### `AdminShell`

**Look**

- Full-height `min-h-screen bg-canvas`
- Desktop (`lg+`): CSS grid `16rem | 1fr`
- Sidebar: sticky, full viewport height, `border-r border-hairline`, `bg-canvas`
- Content: `max-w-6xl mx-auto px-4 py-8 sm:px-6 sm:py-10 xl:px-10`

**Sidebar stack**

1. **Brand block** (`border-b border-hairline px-6 py-6`)
   - Product name: `font-sans text-lg font-semibold tracking-[-0.02em] text-ink`
   - “Admin” tag: `ml-2 font-mono text-[10px] uppercase tracking-[0.1em] text-ink-3`
   - One-line purpose: `mt-1 text-xs text-ink-3`
2. **`AdminNav`** (scrollable `flex-1`)
3. **Footer** (`border-t border-hairline p-4`)
   - Optional email: `font-mono text-[10px] text-ink-3 truncate`
   - Actions: shadcn `Button` `outline`/`ghost` `size="sm"` — “View site”, “Sign out”

**Page header** (inside content column)

```
kicker   font-mono text-[10px] uppercase tracking-[0.1em] text-ink-3
title    font-sans text-[30px] sm:text-[36px] font-medium tracking-[-0.025em] text-ink
subtitle text-sm sm:text-[15px] leading-6 text-ink-2 max-w-2xl
meta     font-mono text-[10px] uppercase tracking-[0.06em] text-ink-3  (e.g. Updated …)
actions  shadcn Button group, size="sm", shrink-0
```

Header sits on `border-b border-hairline pb-7 mb-8 sm:pb-8 sm:mb-10`.
Children stack with `space-y-6`.

### `AdminMobileNav` (`< lg` only)

- Sticky bar `h-14 border-b border-hairline bg-canvas`
- Left: mono “{Product} / Admin” + current section label
- Right: shadcn `Button` `outline` `icon` → opens `Sheet` `side="left"`
- Sheet width `min(88vw, 22rem)`, `bg-canvas`, nav items same as desktop

---

## 3. Navigation

### `AdminNav`

Group destinations under labels (e.g. Monitor / Catalog / Distribution):

| Part | Look |
| --- | --- |
| Group label | `px-3 font-mono text-[10px] uppercase tracking-[0.1em] text-ink-3` |
| Item | `block rounded-md border-l-2 px-3 py-2.5` |
| Item title | `text-sm font-medium` |
| Item description | `mt-0.5 text-xs leading-4 text-ink-3` |
| Active | `border-accent bg-canvas-hover text-ink` + `aria-current="page"` |
| Idle | `border-transparent text-ink-2 hover:bg-canvas-hover hover:text-ink` |

Use Next.js `Link`. No icons required in nav; if used, lucide 16px, same optical size.

Keep **5–9** primary destinations. Group; don’t dump a flat list of 20.

---

## 4. Metrics & sections

### `AdminStat`

Compact metric tile — **not** a marketing KPI card.

```
container  rounded-lg border border-hairline bg-card p-4 sm:p-5
           (alert → border-err)
label      font-mono text-[12px] uppercase tracking-[0.08em] text-ink-2
value      mt-2 font-mono text-[26px] leading-8 tabular-nums text-ink truncate
           (alert → text-err)
hint       mt-1 text-xs text-ink-3 truncate
```

Layout stats in a responsive grid: `grid gap-3 sm:grid-cols-2 xl:grid-cols-4`.

### `AdminCard`

Section container for related content.

```
section    rounded-lg border border-hairline bg-card p-5 sm:p-6
           (alert → border-err)
title      text-sm font-medium text-ink
description mt-1 text-sm leading-5 text-ink-2 max-w-2xl
action     trailing slot (shadcn Button size="sm")
body       space-y-2
```

Do **not** nest cards inside cards. Do not add drop shadows on cards.

### `AdminRow`

Key/value row inside a card:

```
row    flex justify-between items-baseline gap-4
label  font-mono text-[12px] text-ink-2
value  font-mono text-sm tabular-nums text-ink  (alert → text-err)
```

---

## 5. Status & progress

### `AdminStatusMark`

Inline status with dot:

```
wrap   inline-flex items-center gap-1.5 font-mono text-[12px]
dot    size-1.5 rounded-full
       live → bg-ok | alert → bg-err | idle → bg-ink-3
text   live → text-ink | alert → text-err | idle → text-ink-2
```

Use for run state, connection health, sync. For categorical tags in tables, prefer shadcn `Badge` `variant="secondary"` / `outline` / `destructive`.

### `AdminStageBar`

Horizontal stage tracker for pipelines / workflows:

- Equal flex segments; bar `h-1.5 rounded-sm`
- Done = `bg-ink`; current = `bg-ink/60`; todo = `bg-hairline`
- Caption under each: `font-mono text-[10px] uppercase tracking-[0.06em]`
- Current caption `text-ink`; others `text-ink-3`
- Provide `aria-label` with current stage name

### `AdminAlert`

Blocking / important message:

```
role="alert"
border border-err rounded-md p-4 bg-canvas
title  font-mono text-[12px] uppercase tracking-[0.08em] text-err mb-2
body   text-sm / mono for technical detail
```

Or shadcn `Alert` with destructive styling mapped to `--err`.

---

## 6. Lists, tables, empty states

### Tables

Use shadcn `Table`, `TableHeader`, `TableBody`, `TableRow`, `TableHead`, `TableCell`.

| Part | Look |
| --- | --- |
| Head | `font-mono text-[10px] uppercase tracking-[0.08em] text-ink-3` |
| Cell | `text-sm text-ink` |
| Numeric | `font-mono tabular-nums` |
| Row hover | `hover:bg-canvas-hover` |
| Row borders | hairline only; no zebra unless density demands |

Wrap table sections in `AdminCard` when they need a title/action.

### Simple activity / entity lists

Prefer stacked rows inside `AdminCard`:

- Title `text-sm font-medium text-ink`
- Meta line `font-mono text-[11px] text-ink-3`
- Trailing `AdminStatusMark` or `Button` `ghost` `sm`
- Separators: `border-t border-hairline` between rows, not card-per-row

### Empty state

Inside the card/table area:

- One sentence `text-sm text-ink-2`
- Optional mono hint `text-[12px] text-ink-3`
- Optional single `Button` `outline` `sm` for the recovery action
- No illustrations, no dashed “dropzone” art unless the page **is** an uploader

### Loading

- Prefer showing last-known data
- First load: quiet skeleton using hairline blocks matching `AdminStat` / row heights — not a centered spinner page
- Soft refresh: keep content; optional mono “Refreshing…” in header meta

---

## 7. Overlays & forms

| Flow | Component | Look notes |
| --- | --- | --- |
| Confirm destroy | `Dialog` | Title + short consequence + `Button` outline Cancel + `Button` destructive Confirm |
| Create / edit short form | `Dialog` or `Sheet` | Fields with `Label` + `Input`/`Select`; submit `Button` default |
| Mobile nav | `Sheet` left | See shell |
| Row actions | `DropdownMenu` | Same verbs as bulk actions |
| Inline help | `Tooltip` | Keyboard hints, truncated text |

Forms:

- Vertical stack `space-y-4`
- Labels above fields (`Label` + control)
- Helper text `text-xs text-ink-3`
- Errors `text-xs text-err`
- Submit row right-aligned; secondary left/ghost

---

## 8. Forbidden patterns

- Hand-rolled buttons, inputs, modals, dropdowns
- Purple gradients, glow shadows, glassmorphism
- Marketing hero blocks inside admin
- Stat cards with icons + sparkline + “vs last week” by default
- Nested cards, heavy shadows, large radius (`> 12px`) on admin chrome
- Pill soup / chip clouds as primary navigation
- Dark mode unless the product already ships a tokenized dark theme
- Emoji as status indicators
- A second visual language on one route (“this page is special”)

---

## 9. Reference composite API (implement once)

```tsx
// @/components/admin/shell.tsx + ui.tsx
AdminShell({ title, subtitle?, active, generatedAt?, children, jsonHref?, showRefresh?, adminEmail? })
AdminNav({ active })
AdminMobileNav({ active, adminEmail? })
AdminCard({ title, description?, action?, alert?, children })
AdminStat({ label, value, hint?, alert? })
AdminRow({ label, value, alert? })
AdminAlert({ title, children })
AdminStageBar({ stages, stageIndex })
AdminStatusMark({ status, live?, alert? })
```

All clickable chrome inside these composites must call shadcn `Button` / `Sheet` / etc.
Page files compose data + these composites only.
