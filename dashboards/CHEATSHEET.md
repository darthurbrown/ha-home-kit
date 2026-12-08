# Tile cheat sheet

The shared rules behind the cards in [`cards/`](cards/). Keep new tiles consistent with these instead of tweaking from scratch.

## Working method

1. Try design changes on a scratch dashboard only, never on the live wall dashboard.
2. Once a look is liked, save it as a template (placeholders, rules, a worked example).
3. Roll it out to the live dashboard deliberately.

## Tile types at a glance

| Type | Size | The rule |
|---|---|---|
| Frosted photo tile | any | Dimmed photo behind 78% dark frosted cards (CSS below). |
| Room button | 3x2 | No entity, navigate only, 42px icon, bold label. |
| Light toggle tile | 3x2 | Vertical quick toggle: room on top, icon + On/Off centered, short name at the bottom. 1px amber border when on, white when off. No toggle feature. |
| Load card | 6x2 | Title left, bold On/Off right, watts and amps right-justified. CSS-only slider (display only). |
| Dimmable light | 6x2 | Title left at 20px, bold On/Off right, brightness %, real `light-brightness` slider. No toggle feature. |
| Fan + light combo | 6x4 | Frosted stack: 20px fan title, 16px light title, On/Off plus % on both rows. |
| Smoothed area chart | any | Filled, smooth 24 h graph via `apexcharts-card`. |
| Needs Attention box | any | Tappable items that open more-info; the box hides itself when empty. |
| Back button | 3x1 | Compact frosted Back with a left arrow and a press flash. |
| Alarm Stop / Snooze | 6x3 each | Large frosted buttons labeled exactly **Stop** and **Snooze**, shown only while ringing. Red Stop, amber Snooze. |

## Frosted photo-tile style

**Page background:** a 0.38 black overlay on the photo:

```
linear-gradient(rgba(0,0,0,0.38), rgba(0,0,0,0.38)), center / cover no-repeat fixed url('/local/your-background.jpg')
```

**Tiles:** 0.25 color tint over a 78% dark frost, 10px backdrop blur, a brighter 1px border at 0.70 opacity, brighter icons, bold white labels with a soft text shadow. Border radius 20px on buttons, 16px on data tiles.

```css
background: linear-gradient(rgba(R,G,B,0.25), rgba(R,G,B,0.25)), rgba(10,12,18,0.78) !important;
backdrop-filter: blur(10px);
-webkit-backdrop-filter: blur(10px);
border: 1px solid rgba(R2,G2,B2,0.70);
```

Labels: `font-weight: 700; color: #fff; text-shadow: 0 1px 3px rgba(0,0,0,0.8)`.

**Section headings** sit on dark pills: `background: rgba(8,10,16,0.72)`, 10px blur, `border-radius: 999px`, `border: 1px solid rgba(255,255,255,0.28)`, white text at weight 800, `padding: 6px 16px 6px 12px`.

Copy an existing tile's tint and border colors (see the color table in the [README](README.md)); don't invent new values.

## Helpers

Colors for the "on" state and the press flash come from helpers so they're never hard-coded in a card:

- `states('input_text.dashboard_on_shade')` (default `rgba(3,169,244,0.30)`)
- `states('input_text.dashboard_press_shade')` (default `rgba(3,169,244,0.25)`)

## Title size

Home Assistant's tile already sets `.primary { font-size: var(--tile-info-primary-font-size) }` from `--ha-tile-info-primary-font-size` (default 14px). That rule beats a same-specificity card-mod `em` size, so the title barely moves.

- Set `--ha-tile-info-primary-font-size` (and the older `--tile-info-primary-font-size`) on `ha-card`. Add a `!important` shadow-root backup if needed.
- On/Off lives on `.primary:after`, where `em` is relative to `.primary`. Never size it in `em`. Use `calc(var(--ha-font-size-m) * 1.1875)` (about 16.6px at the 14px default). Brightness % is `calc(var(--ha-font-size-m) * 1.0625)` (about 14.9px).
- Title and On/Off stay on one line (`white-space: nowrap`).

## Vertical centering fix (tiles with a second line under the title)

When a tile injects a second line (brightness %, watts), it pulls the icon down and the slider overlaps. The fix:

- `align-items: center` on `ha-tile-container` `.content`.
- Render the extra line as `.info:after` with `position: absolute; top: 100%`.
- Reserve room under the title row: `padding-bottom: calc(var(--ha-font-size-m) * 1.0625 * 1.2)`.
- Set `overflow: visible !important` on `ha-tile-info` `:host` and `.info`, and `ha-tile-info { overflow: visible !important; }` inside `ha-tile-container$`, so the absolutely positioned line isn't clipped.
- Keep the status Jinja on **one line**. A newline between `%` and `}` splits the `{% set %}` closer and can hide the %.
- Use `\0000a0` (non-breaking space) before `%`, `W`, `A`. Never use `\A` immediately before a hex letter (it renders a different character); use `\00000A` for newlines.

## Light toggle tile notes

- Grid 3x2 with **`min_columns: 3` and `min_rows: 2`**. A horizontal tile defaults to `min_columns: 6`, so `columns: 3` alone is ignored.
- In frontend 20261028.8, `ha-tile-container` **slots** the icon and info into `.content`. Selectors like `ha-tile-icon { grid-row }` inside `ha-tile-container$` don't match slotted nodes. Use `::slotted([slot="info"])` / `::slotted([slot="icon"])` with a `1fr auto 1fr` grid.
- Collapse the fixed info height: set `--ha-tile-info-min-height`, `--ha-tile-info-primary-min-height`, `--_tile-info-fixed-min-height`, `--_tile-info-fixed-primary-min-height` to `auto`, and `min-height: 0` on `:host`, `.info`, `.primary`.
- Center icon + On/Off as a unit: `ha-tile-icon` `:host` is `width: max-content`, and reset the slotted icon's `padding: 6px; margin: -6px`.
- Labels are set in the card (`name` on top, `--tile-bottom-label` at the bottom via `.content::after`), not derived from the entity's friendly name.
- Border: 1px amber when on, 1px white when off. Icon 28px, title 15px bold, On/Off and bottom label 14px bold.

## Fan + light combo notes

- A bare `vertical-stack` has no `ha-card`, so the frost can't sit on it. The card is a `custom:mod-card` (bundled with card-mod) wrapping a `vertical-stack` of two tiles.
- Official tile features bind only to the tile's main entity. A native light slider can't live on the fan tile, hence two stacked tiles in one shell.
- **Hoist the status CSS onto the outer mod-card.** Inner `card_mod` on tiles inside a stack doesn't apply (`hui-card` has no shadow root). Pierce `hui-vertical-stack-card$` then `hui-card:nth-child(n) hui-tile-card$` then `ha-tile-info$` / `ha-tile-container$`. The template repeats `nth-child`, `nth-of-type`, and `#root >` selectors as fallbacks.
- `fan-speed` with `style: slider` only renders on newer frontends. Older ones ignore the key and show speed buttons. `percentage_step` is an entity attribute, not a card key.
- Reverse/direction isn't on the tile; it's in the long-press more-info dialog.

## Load card notes

- No `features` at all. The slider is CSS-only (`ha-card::after`, `pointer-events: none`). A real toggle feature fired on iPhone long press.
- Tap and icon tap toggle. Hold and double-tap navigate to the Consumption subview.
- Use a **real** current sensor. Never compute amps from watts.
- Consumption subview: compact Back (28px tall), heading, 24 h energy-change graph, rolling 24 h Total/Average/Max/Min statistic cards, 48 h graph. `max_columns: 1`.

## Smoothed area charts

`custom:apexcharts-card` with `graph_span: 24h`, series `type: area`, `curve: smooth`, stroke width 3, vertical gradient fill (`opacityFrom: 0.65` to `opacityTo: 0.05`).

## Needs Attention box

List only things that need a look; each item opens more-info for the affected device. When the list is empty, `card_mod` sets `display: none` on `:host` and `#root` so the whole box disappears.

## Navigation and layout

- Organize by activity, not by device. At most three levels deep: Home, then a room or Energy, then a Consumption subview.
- One-tap favorites on Home. Every page has an easy Back.
- Use color only when it means something (tint, on-shade, alert box).
- Night mode on a wall tablet: darker header gradient and a quieter shadow when `sun.sun` is `below_horizon`. It's header styling, not a theme swap.

## iPhone hardening (all tiles)

`-webkit-touch-callout: none; -webkit-user-select: none; user-select: none; -webkit-tap-highlight-color: transparent;`. Don't set `pointer-events: none` on a live slider.
