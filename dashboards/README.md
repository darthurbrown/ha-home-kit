# Dashboards: frosted card templates

A small set of card-mod based Lovelace cards with one consistent look: **frosted dark tiles** (a 25% color tint over a 78% dark frost, 10px backdrop blur, 1px bright border), **amber when on**, bold white labels, and a blue "on shade" that comes from two helpers so you can re-theme everything in one place.

> Screenshots: _placeholder, add your own captures here_
>
> `docs/images/dimmable-light.png`, `docs/images/light-toggle-tile.png`, `docs/images/fan-light-combo.png`, `docs/images/room-button.png`

Tested on Home Assistant 2026.11 with frontend 20261028.8 and card-mod 4.x. Selectors that pierce `ha-tile-container` / `ha-tile-info` can move between frontend releases, so if a card looks off after an upgrade, check the [cheat sheet](CHEATSHEET.md) first.

## Requirements

- [card-mod](https://github.com/thomasloven/lovelace-card-mod) (HACS)
- Two `input_text` helpers that hold the on-shade and press-flash colors:

```yaml
input_text:
  dashboard_on_shade:
    name: Dashboard on shade
    initial: "rgba(3,169,244,0.30)"
    max: 60
  dashboard_press_shade:
    name: Dashboard press shade
    initial: "rgba(3,169,244,0.25)"
    max: 60
```

- For the load card: a switch with a **real** power sensor (W), a **real** current sensor (A), and an energy sensor (kWh). Amps are never computed from watts.
- For the Stop/Snooze buttons: the [wake-up alarm package](../packages/wakeup_alarm/).

## The cards

| File | What it is | Size |
|---|---|---|
| [`cards/dimmable_light.yaml`](cards/dimmable_light.yaml) | Title left, bold On/Off right, brightness % under it, real brightness slider. Tap toggles, hold opens more-info. | 6x2 |
| [`cards/fan_light_combo.yaml`](cards/fan_light_combo.yaml) | Ceiling fan with a separate dimmable light: one frosted shell around two stacked tiles (fan title 20px, light title 16px), each with On/Off and %. | 6x4 |
| [`cards/light_toggle_tile.yaml`](cards/light_toggle_tile.yaml) | Quick-toggle tile for a Favorites view: room on top, icon + On/Off in the middle, short name on the bottom. Amber border when on, white when off. | 3x2 |
| [`cards/room_button.yaml`](cards/room_button.yaml) | Frosted photo-style navigation button. Navigate only, never toggles. | 3x2 |
| [`cards/small_nav_button.yaml`](cards/small_nav_button.yaml) | Compact frosted Back button. | 3x1 |
| [`cards/load_card.yaml`](cards/load_card.yaml) + [`cards/load_card_consumption_subview.yaml`](cards/load_card_consumption_subview.yaml) | Switchable metered load (water heater style): On/Off, watts, amps, CSS-only usage bar, and a per-load Consumption subview on long press. | 6x2 |
| [`cards/alarm_stop.yaml`](cards/alarm_stop.yaml), [`cards/alarm_snooze.yaml`](cards/alarm_snooze.yaml) | Large red Stop and amber Snooze buttons that only appear while the wake-up alarm is ringing. | 6x3 each |

## How to use a card

1. Open the YAML file and read the placeholder list in the header comments.
2. Replace every `__PLACEHOLDER__` (find/replace the whole file). Placeholders are plain double-underscore tokens on purpose: the card CSS already contains Home Assistant Jinja (`{{ states(...) }}`), so `{{ }}` can't be used for fill-ins.
3. Paste the result into a dashboard card's YAML editor (or into a `sections` view's `cards:` list). Drop the leading comment lines if you like.
4. Pick colors from the known-good set below rather than inventing new ones, so tiles stay consistent.

| Color | `__TINT_RGB__` | `__BORDER_RGB__` / `__ICON_RGB__` |
|---|---|---|
| amber | `255,193,7` | `255,216,99` |
| orange | `255,152,0` | `255,189,92` |
| blue | `33,150,243` | `112,192,255` |
| red (Stop) | `244,67,54` | `255,122,112` |

Worked example, a dimmable lamp:

| Placeholder | Value |
|---|---|
| `__ENTITY__` | `light.living_room_lamp` |
| `__NAME__` | `Lamp` |
| `__ICON__` | `mdi:lamp` |
| `__TINT_RGB__` | `255,193,7` |
| `__BORDER_RGB__` / `__ICON_RGB__` | `255,216,99` |

## Rules that apply to every card

- **Never** add a `toggle` card feature (`hui-toggle-card-feature`). On iPhone a long press fired it and toggled the device. Tap actions use `toggle`, hold/double-tap use `more-info` (or `navigate` for navigation cards).
- Set tile title size with `--ha-tile-info-primary-font-size`, not an `em` size on `.primary`. See the [cheat sheet](CHEATSHEET.md#title-size).
- Don't toggle real devices to test a card. Try styling on a scratch dashboard first, then copy.

## Cheat sheet

[`CHEATSHEET.md`](CHEATSHEET.md): the shared frost CSS, tile-by-tile rules, and the gotchas we hit (title size, vertical centering, clipped % line, slotted tile children, grid minimums).
