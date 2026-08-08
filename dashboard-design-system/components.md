# Component look (dashboard primitives)

How shadcn primitives should **appear** in dashboard / admin UI. For admin shell
composites (`AdminShell`, `AdminStat`, …) see `dashboard-product-design-standard`
→ `components.md`.

## Surfaces

| Element | Look |
| --- | --- |
| Page | `bg-canvas text-ink` |
| Card / panel | `rounded-lg border border-hairline bg-card p-5 sm:p-6` — no shadow |
| Sidebar | `bg-canvas border-r border-hairline` |
| Sticky mobile bar | `h-14 border-b border-hairline bg-canvas` |
| Divider | `border-hairline` or shadcn `Separator` |

## Button

- Default: ink fill, canvas label, `rounded-md` / `rounded-lg` per shadcn
- Outline: hairline border, transparent fill, hover `bg-canvas-hover`
- Ghost: no border at rest, hover muted fill
- Destructive: err-tinted per shadcn destructive mapping
- Min touch ~36px in toolbars (`size="sm"` / `default`); icon buttons square

## Input / Textarea / Select

- Hairline border, canvas fill, mono value text preferred for IDs/filters
- Placeholder `text-ink-3`
- Focus: accent ring + ink border
- Radius `rounded-md` (6–8px)
- Disabled: opacity, not a new gray

## Checkbox / Switch

- Use shadcn as-is with themed primary/ink
- Align with label baseline; label is shadcn `Label`
- Never replace with custom CSS toggles

## Badge

| Meaning | Treatment |
| --- | --- |
| Neutral meta | `variant="secondary"` or `outline` |
| Danger | `destructive` |
| Counts | mono small tabular nums inside Badge |

No rainbow category colors. Limit to ink / muted / err / ok via status marks.

## Table

- Head: mono uppercase meta (`text-[10px] text-ink-3`)
- Body: `text-sm text-ink`
- Numbers: mono + `tabular-nums`
- Row hover: `bg-canvas-hover`
- No zebra by default; no card-per-row

## Dialog

- Canvas surface, hairline border
- Title: sans medium; description: `text-ink-2`
- Footer: secondary left/outline, primary right; destructive confirm uses
  `variant="destructive"`
- Esc + focus trap: default shadcn behavior — do not bypass

## Sheet

- Used for mobile nav and larger create/edit flows
- `bg-canvas`, width ≤ `22rem` for nav sheets
- Same token language as dialogs

## Dropdown menu / Popover / Tooltip

- Canvas popover surface, hairline border
- Menu items `text-sm`; destructive items use destructive text
- Tooltip: short meta; never hide essential actions in tooltip-only UI

## Alert

- Error/blocking: border `err`, mono uppercase title in `text-err`
- Info: hairline border, ink text — no blue info boxes unless tokenized

## Tabs

- Underline or muted inactive text (`ink-2` / `ink-3`)
- Active: `ink` + accent or ink indicator — match shadcn tabs, themed
- Do not use pill tab bars as primary app navigation (sidebar owns destinations)

## Icons

- `lucide-react`, default `size-4`
- Optical consistency within a toolbar
- Icon-only → `aria-label`
- One metaphor per concept app-wide

## Links

- Text links in content: `text-ink` underline on hover, or `accent-text` sparingly
- Navigation: use sidebar/`Link` styles — not button styling unless it is an action
