# ha-home-kit

**A solo homeowner's Home Assistant setup, built with a team of AI agents ([Grok Bot](https://grok.com)).**

One person, one house, a lot of devices. These are the pieces of that setup that turned out to be reusable: dashboard cards with a consistent frosted look, automation blueprints, a full wake-up alarm, and the hard-won notes on getting Bluetooth sensors and camera motion to behave.

The house runs on Home Assistant with solar and battery monitoring, Shelly relays and meters, WLED, IP cameras behind an NVR, a wall-mounted tablet dashboard, and Sonos. The setup work is done in chat with three Grok Bot agents: a lead agent for home automation, one for the daily briefing, and one for household tasks. The lead agent reads the live system, proposes a change, and only changes anything after approval, with a backup and rollback note for each change. This repo is the shareable output of that work, with everything personal stripped out.

## Also by me: Domino

**[Domino for Home Assistant](https://github.com/darthurbrown/ha-domino)** is a read-only dependency and impact map: it shows what falls over when one device does. Version 1.0 is out now. It is a companion to [Spook's X-ray](https://spook.boo/xray).

> Screenshots: _placeholders, add your own._
>
> - `docs/images/wall-dashboard.png`
> - `docs/images/dimmable-light-card.png`
> - `docs/images/wakeup-alarm-page.png`

## What's inside

| Folder | What you get |
|---|---|
| [`dashboards/`](dashboards/) | Frosted card-mod templates: dimmable light, fan + light combo, quick-toggle tile, room navigation button, small Back button, load card with a Consumption subview, and alarm Stop/Snooze buttons. Plus a [cheat sheet](dashboards/CHEATSHEET.md) of the CSS gotchas. |
| [`blueprints/`](blueprints/) | Motion light that respects a manual "on"; room motion light with day/night brightness; wireless button toggles for one light or a pair. |
| [`packages/wakeup_alarm/`](packages/wakeup_alarm/) | A Sonos wake-up alarm: weekday/weekend times, fade-in, skip tomorrow, a one-time "Tomorrow Only" alarm, stop and snooze. |
| [`docs/`](docs/) | [Making a Shelly BLU Motion reliable](docs/reliable-ble-motion-sensor.md) (extra scanners, ESPHome proxy, the encryption and firmware gotcha) and [camera/NVR motion over ONVIF](docs/camera-nvr-motion-onvif.md) (with sensitivity tuning). |

## Requirements

- **Home Assistant** 2024.10 or newer for the blueprints and packages (they use the current `triggers:` / `actions:` syntax); the dashboard cards were tested on 2026.11.
- **[card-mod](https://github.com/thomasloven/lovelace-card-mod)** for every dashboard card.
- **Shelly / BTHome** for the BLU button and motion sensor examples. Any `event` entity works as a button, and any `binary_sensor` as a motion sensor.
- **ONVIF** for camera/NVR motion. The blueprints work with any motion sensor.
- **Sonos** for the wake-up alarm.
- Optional: the Companion app (alarm notification buttons), `apexcharts-card` (the chart style in the cheat sheet).

## Quick start

1. **Cards:** read [`dashboards/README.md`](dashboards/README.md), create the two helper entities, replace the `__PLACEHOLDERS__` in a card, and paste it in.
2. **Blueprints:** copy `blueprints/*.yaml` to `config/blueprints/automation/ha-home-kit/`, then create automations from them in the UI.
3. **Alarm:** follow [`packages/wakeup_alarm/README.md`](packages/wakeup_alarm/README.md).

## Status and honesty notes

- The cards and the alarm package come from configurations running in a real house. The blueprints and the generic alarm package were rewritten from those to remove hard-coded entities and have not been run through a fresh Home Assistant yet. Test in your own setup and check traces.
- Everything here is scrubbed of names, addresses, IPs, device ids, and secrets. Entities are generic placeholders.
- Home Assistant frontend internals change. If a card looks different after an upgrade, see the cheat sheet.

## Roadmap

This is a living project. Longer-term plans:

- **User's manual.** Plain-language guides for everyone in the house: what each dashboard page does, what each button and alarm does, and what to try when something doesn't respond.
- **Schematics.** Wiring diagrams for relays and energy meters, a network and VLAN layout, and how the Bluetooth scanners and proxies cover the house.
- **Installation notes and tips.** Step-by-step write-ups for each device that was added (Shelly relays, BLU sensors and buttons, camera NVRs, ESPHome proxies), including the gotchas found along the way.
- **Reference guide.** An index of every automation, helper, script and dashboard card: what it does, what it depends on, and how to roll it back.

## License

[MIT](LICENSE).
