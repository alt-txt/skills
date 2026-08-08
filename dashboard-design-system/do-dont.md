# Do / Don’t (dashboard)

## Do

- Apply this system **only** on dashboard / admin routes
- Use CSS variables from [tokens.md](tokens.md) for every color/radius
- Use shadcn for every interactive control
- Keep dashboard UI flat: hairline borders, no card shadows
- Primary actions = ink fill; accent = focus + active rail only
- Mono for meta, stats, IDs, timestamps
- Lucide icons at a consistent size
- Honor `prefers-reduced-motion` and visible `:focus-visible`
- Put new reusable looks into this skill / admin catalog—not one-off page CSS

## Don’t

| Don’t | Why |
| --- | --- |
| Use this system on marketing/landing pages | Out of scope |
| Hand-roll Button/Input/Modal/Select | Breaks a11y + consistency |
| Purple gradients / glow / glass | AI-default look; not this system |
| Accent-filled primary buttons | Accent is signal, not chrome fill |
| Dark mode without full token set | Half-inverted UI |
| Serif in dashboard chrome | Wrong surface language |
| `rounded-full` pills for nav/actions | Wrong density language |
| Marketing heroes inside admin | Wrong surface |
| Raw hex in components | Token drift |
| Emoji as status | Use `ok`/`err` + text/dot |
| Second icon pack | Lucide only |
| Nested card shadows | Flat system |
| Per-page “special” themes | One dashboard system |

## Quick visual test

If you remove the product name from the admin UI, it should still read as **this**
dashboard system (canvas paper, ink type, hairline structure, quiet accent)—not
as a generic shadcn demo or a marketing page.
