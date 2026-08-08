# Visual system

Rules for structure and perception. **Do not copy a specific product’s palette, logo, or type family.** Choose a brand-appropriate typeface and color system, then apply these roles.

## Spacing system

- Use a **4px base** (or 4/8) scale exclusively: 2, 4, 8, 12, 16, 24, 32, 48.
- Pack related items tightly; separate unrelated groups with larger gaps—not borders alone.
- Row padding should create clickable height (≥32–36px targets) without ballooning to marketing-scale whitespace.
- Align icons, labels, and trailing metadata to shared vertical axes in sidebars and lists—alignment is felt even when unnoticed.

## Typography hierarchy

Define roles, not one-off sizes:

| Role | Use |
| --- | --- |
| Display / Title | Rare page titles |
| Body | Primary readable content |
| Body emphasis | Titles inside dense lists |
| Small | Secondary metadata |
| Mini | Rare tertiary chrome |

Rules:

- Prefer a **tight productive scale** (body often ~13–14px equivalent) for work apps.
- Limit weight changes; use color/opacity hierarchy before introducing many weights.
- Truncate with purpose; ensure full text via tooltip or peek.
- Monospace only for ids, code, and numbers that benefit from alignment.

## Density

- Default to **comfortable-dense**: more rows per screen than consumer apps; less cramped than classic enterprise grids.
- Offer a density toggle only if user research shows split populations; default must still be excellent.
- Reduce chrome (borders, extra headers) before reducing content size.

## Whitespace

- Whitespace is structure, not decoration.
- Prefer aligning to a grid over equal padding everywhere.
- Avoid empty hero regions inside tools; dashboards are for work, not brand moments.

## Icon usage

- Icons are accelerators for recognition, not decoration.
- One metaphor per concept app-wide (status, priority, assignee).
- Pair icons with labels in navigation; icon-only only when space-constrained and tooltip+shortcut exist.
- Keep icon optical size consistent within a region.

## Elevation & shadows

Define a small elevation ladder:

| Level | Typical use |
| --- | --- |
| Base | App background |
| Surface | Panels, sidebar |
| Low | Buttons, inputs resting |
| Medium | Popovers, dropdowns |
| Float | Command palette, modal |

Shadows should be **subtle and consistent**; prefer opacity/stacking of surfaces over dramatic drop shadows. Dark and light themes need separately tuned elevation (don’t invert blindly).

## Borders & separators

- Prefer soft separators (low-contrast hairlines) over heavy boxes.
- Use borders to define regions sparingly; rely on background shifts when possible.
- Avoid “cardifying” every row—rows in a list are content, not certificates.

## Visual grouping

- Group by proximity first, shared background second, rules third.
- View headers: title left; filters flexible middle; display actions right.
- Metadata trailing edge: align columns across rows for scanability.

## Alignment & rhythm

- Establish constant left text inset for lists (accounting for checkbox/glyph gutters).
- Keep action icon columns right-aligned.
- Repeated components must share heights so scrolling feels metrical.

## Page anatomy (visual)

```
┌─ Sidebar ─┬─ Tabs / window chrome ─────────────────────┐
│ dest      ├─ View header (title · filters · display) ─┤
│ dest      ├─ Main canvas ──────────────┬─ Context ────┤
│ fav       │ list / board / timeline    │ properties   │
│           │                            │ activity     │
└───────────┴────────────────────────────┴──────────────┘
```

Stress-test: Inbox, list, board, entity, settings tables, empty, overflow menus—all must share the same chrome logic.

## Color (roles only)

Implement semantic roles; pick your own hues:

- **Backgrounds**: base, elevated, hover, active, selected
- **Text**: primary, secondary, tertiary, disabled
- **Controls**: border, focus ring, accent
- **Semantics**: success, warning, danger, info (and status/priority if domain needs)

Prefer perceptually uniform generation (e.g. LCH-like) for theme families and a **contrast parameter** for accessibility themes. Limit accent chrome so content carries hierarchy.

## Motion

- Microfeedback: ~100ms (often **0ms on enter**, short fade on exit — asymmetric)
- Standard transitions: ~100–150ms
- Larger layout moves: ≤250ms; prefer not to animate list reflows at all
- Ease-out for entrances that must animate; never block input
- Animate **opacity/transform** only; occasional color; **never** width/height/top/left/margin
- Motion should **originate from the triggering control** (spatial continuity), not decorate randomly
- No transitions on rapid list highlight moves (j/k)
- Respect `prefers-reduced-motion` — reduce to opacity cuts or instant swaps
