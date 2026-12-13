> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# CSS design tokens

All colors are OKLCH custom properties on `:root`. Roles, not names: `--canvas`/`--surface`/`--surface-2`/`--surface-3`, `--line`/`--line-2`, `--ink`/`--ink-2`/`--ink-3`, one `--accent` (+`-hover`/`-on`/`-soft`/`-line`), semantics `--ok`/`--warn`/`--err`, and the three people as *data* hues `--p-shelley`/`--p-dirk`/`--p-maeve`. Type scale `--t-2xs … --t-3xl` (fixed rem, ratio ~1.2), spacing `--s-1 … --s-10`, radii `--r-*`. Never hardcode a hex.

Rules this stylesheet holds itself to (from the `impeccable` craft floor):

- **no emoji as icons** — use `ic("name")`
- **no eyebrow/kicker above a heading** — the heading carries itself
- **no colored `border-left` over 1px** on cards or rows
- **no stack of identical icon+heading+text cards** as page structure — the day view is a list with hairlines
- monospace (`--num`) only for measurement: times, dates, counts, quantities — with `tabular-nums`
- browser surfaces are themed: `::selection`, `caret-color`, `:focus-visible`, scrollbars
- every interactive element has hover / focus / active / disabled

# Themes

Three states, per the token pattern: bare `:root` carries the complete light palette, `@media (prefers-color-scheme:dark)` guarded as `:root:not([data-theme="light"])` redefines **only the tokens**, and `:root[data-theme="dark"]` redefines them again so an explicit choice wins in both directions. Never declare a color solely inside a media or `[data-theme]` block — it would not apply in the un-stamped "system" state.

`S` does not hold the theme; `wm_theme_v1` does (`auto` | `light` | `dark`), applied by `applyTheme()` before the first render. The dark palette is composed, not inverted: accents move *up* in lightness so they still read on a dark ground, and `--on-person` flips from white to near-black because the person hues get lighter.

Measured with a canvas-based sRGB conversion (`scratchpad/dark.js`) across eleven foreground/background pairs: both themes pass WCAG AA on all of them.

# Responsive

One breakpoint that matters: **900px**. Below it, bottom nav and one day at a time. Above it, the nav becomes a left sidebar and `.planner` becomes a two-column grid — week rail plus summary on the left (`.railcol`, sticky), the selected day on the right. `.railcol{display:contents}` on mobile so the single "Plan de week" button can be reordered instead of duplicated. A second breakpoint at 1280px widens the content and the rail. `.meal` switches to a stacked grid under 560px so the slot label sits above the recipe name.

# Onboarding tour

`TOUR` is a flat array of 13 steps, each `{titel, tekst, icoon, markeer?, doe?}` — `markeer` is a CSS selector to ring, `doe` runs before the step renders (switch view, open a sheet). `S.tour` holds the index, `null` when closed; `wm_tour_v1` remembers that it has been seen and the tour auto-starts 600 ms after the first render only when that key is absent. It can be restarted from the sync sheet.

The tour deliberately does **not** go through `modalOpen()`: the page must stay scrollable so `tourMarkeer()` can bring the ringed element into the free space above the card. Layering is scrim (z 150, `pointer-events:none`) → `.tour-uitgelicht` (151) → `.tour` card (153), and `body.tour-actief .app{padding-bottom:70vh}` so even the last element on the page can scroll clear of the card. When touching any of this, verify on iPhone-size: the ring must never sit behind the card.
