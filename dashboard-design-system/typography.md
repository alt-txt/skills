# Typography (dashboard only)

## Families

| Role | Stack | Where |
| --- | --- | --- |
| Sans | Geist Sans → `ui-sans-serif, system-ui, sans-serif` | Dashboard UI |
| Mono | Geist Mono → `ui-monospace, monospace` | Kickers, stats, IDs, timestamps, code, ops buttons |
| Serif | — | **Not used** in dashboard chrome |

Load via `next/font`. Expose as `--font-sans` and `--font-mono`.

## Locked roles

| Role | Spec | Use |
| --- | --- | --- |
| Page title | `font-sans text-[30px] sm:text-[36px] font-medium tracking-[-0.025em] text-ink` | Admin / settings H1 |
| Section title | `text-sm font-medium text-ink` | Card headers, panel titles |
| Body | `text-sm leading-6 text-ink` | Primary readable copy |
| Body muted | `text-sm leading-6 text-ink-2` | Subtitles, descriptions |
| Nav item | `text-sm font-medium` | Sidebar labels |
| Nav description | `text-xs leading-4 text-ink-3` | Sidebar secondary line |
| Kicker / meta | `font-mono text-[10px] uppercase tracking-[0.1em] text-ink-3` | Eyebrows, “Updated …” |
| Table head | `font-mono text-[10px] uppercase tracking-[0.08em] text-ink-3` | Column labels |
| Stat value | `font-mono text-[26px] leading-8 tabular-nums text-ink` | Metric numbers |
| Stat label | `font-mono text-[12px] uppercase tracking-[0.08em] text-ink-2` | Metric captions |
| Helper | `text-xs text-ink-3` | Field help |
| Error text | `text-xs text-err` | Field / form errors |
| Ops button label | `font-mono text-[11px] uppercase tracking-[0.08em]` | Optional on dense admin CTAs |

## Rules

- Prefer **color/opacity hierarchy** over many weights (regular + medium is enough).
- Numeric columns and stats: always `tabular-nums` + mono.
- Truncate long strings; full value via `Tooltip` or peek panel.
- Do not use display/marketing sizes (`text-5xl+`, hero tracking) in dashboards.
- Do not mix serif into admin shell, tables, or forms.
