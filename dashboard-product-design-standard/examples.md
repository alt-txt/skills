# Examples — before / after critiques

Concrete critiques for dashboard surfaces. Apply the locked tokens + shadcn
catalog in [components.md](components.md)—do not invent a parallel look.

---

## 1. Issue / ticket list

**Before (common failure)**  
Every row shows: checkbox, type icon, id, title, description snippet, 6 tags, assignee avatar, reporter, created, updated, due, estimate, sprint, watchers, comment count, attachment count. Heavy card chrome, 16px gaps, “Edit” button per row.

**Problems:** Cognitive overload; low rows-per-screen; mouse tax for property changes; description duplicates the entity page.

**After (standard)**  
shadcn `Table` (or dense `AdminCard` rows): identity · title · 2–4 critical props
(`AdminStatusMark`, priority, assignee, age). Hover reveals shadcn `Checkbox`
without layout shift. Property edit via `Popover`/`Select`. Row menu =
`DropdownMenu`. Cmd/Ctrl-K for verbs.

**Why better:** Scan → decide → act stays in one viewport. Detail is progressive.

---

## 2. Settings people page

**Before**  
Stacked profile cards with large avatars, role dropdowns buried in “Manage,” no sort, search only by exact email.

**After**  
shadcn `Table` inside `AdminCard`: name, email, role, last active, teams.
Column sort/filter. Bulk role via selection + same `DropdownMenu` verbs.
Primary invite = `Button` `size="sm"`.

**Why better:** Settings for resources are operational surfaces, not marketing layouts.

---

## 3. Create flow

**Before**  
Full-page wizard: 12 required fields, custom field builder, “configure workflow” gate before first save.

**After**  
shadcn `Dialog` or `Sheet`: `Label` + `Input`/`Select`; title required;
status/priority/assignee defaulted from context. Optional fields collapsed.
Submit `Button` `default` `sm`. Cmd/Ctrl-Enter creates and opens another.

**Why better:** Time-to-first-record beats completeness theater.

---

## 4. Review queue (inbox / support)

**Before**  
Click notification → full entity route → browser back → lose scroll position. Repeat.

**After**  
Split view: list left, entity right. j/k moves selection and updates preview. Snooze/done/assign without leaving. Esc returns focus to list.

**Why better:** Triage is a rhythm; navigation thrash kills it.

---

## 5. Filters

**Before**  
Modal with 20 checkboxes; “Apply”; URL unchanged; can’t share what you see.

**After**  
Composable filter chips in view header; click token to edit operator; save as named view with owner; URL encodes filters; find-in-view (Cmd/Ctrl-F) for ephemeral title narrowing.

**Why better:** Questions teams repeat deserve durable objects; one-offs stay cheap.

---

## 6. Motion / feel

**Before**  
300–500ms height animations on expand; list rows animate position on hover; palette fades in slowly; layout properties animated.

**After**  
Appear ≤100ms (often instant); dismiss ~150ms; motion originates from the control; list keyboard moves have **no** transition; only transform/opacity (and light color); respect reduced motion.

**Why better:** Animation should confirm cause-and-effect, not impose waiting.

---

## 7. Search architecture

**Before**  
One search box that only hits titles via server round-trip; no commands; no recent.

**After**  
Layered retrieval:

| Layer | Job |
| --- | --- |
| Workspace search | Broad entity retrieval |
| Find-in-view | Temporary narrow of current set |
| Recents / open | Resume work |
| Command palette | Actions + navigation + entities |

Rank active work above archived. Prefix scopes (`i `, `p `, `u `) when helpful.

---

## 8. Changelog / quality signal (product practice)

**Before**  
Irregular dump of ticket titles and DB migrations; no visuals; silence for months.

**After**  
Steady cadence; 1–3 user-visible headlines; paper-cuts bundled; screenshot/GIF; author who shipped writes the note; skip internal-only work unless it changes user feel (e.g. latency).

**Why better:** Cadence teaches users (and candidates) that quality and velocity coexist.

---

## Review prompt for agents

When critiquing a dashboard mock or PR:

1. What is the primary job on this screen?
2. What can be removed without harming that job?
3. Where does the keyboard path diverge from the pointer path?
4. What waits on the network that shouldn’t?
5. What configuration is required before value?
6. Does this look like a template, or like a tool shaped for a workflow?
