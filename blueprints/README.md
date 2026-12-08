# Blueprints

Four automation blueprints extracted from a real, running setup. The logic is kept faithful to the original automations; the hard-coded entities became inputs.

| Blueprint | What it does |
|---|---|
| [`motion_light_respect_manual.yaml`](motion_light_respect_manual.yaml) | Motion turns a light or switch on (optionally only after dark) and off after the sensor has been clear for a delay. A helper flag records "motion turned it on", so a light you switched on yourself is never turned off by motion. Restart mode makes pulsing sensors (NVR cameras) restart the countdown. |
| [`room_motion_light_day_night.yaml`](room_motion_light_day_night.yaml) | Room motion light with a day brightness, a dimmer night-window brightness, and an off delay. Same "only turn off what motion turned on" flag. Works across midnight windows. |
| [`button_toggle_light.yaml`](button_toggle_light.yaml) | One press on a wireless button (an `event` entity, such as one button of a Shelly BLU 4-Button Switch via BTHome) toggles a light or switch. |
| [`button_toggle_both_lights.yaml`](button_toggle_both_lights.yaml) | One press turns two lights off if either is on, otherwise turns both on. |

## Install

Copy the files into `config/blueprints/automation/<your-folder>/` and reload, or use Settings > Automations & scenes > Blueprints > Import Blueprint with the raw file URL once this repo is published.

## Helpers you need to create

The two motion blueprints each need a dedicated `input_boolean` (the "motion turned it on" flag). Create one per automation: Settings > Devices & services > Helpers > Create helper > Toggle. Don't share a flag between automations.

## Notes and caveats

- These were converted from working automations but the blueprint versions have not been run through a Home Assistant instance yet. Import one, create an automation from it, and watch the trace the first time.
- The motion blueprints use `mode: restart`. For an NVR camera that pulses motion on and off every ~10 s this is what makes the off delay behave: each new pulse restarts the wait.
- A wait is lost if Home Assistant restarts or automations are reloaded during the countdown. The light stays on with the flag set until the next motion starts a new countdown.
- The room blueprint's off delay stacks on top of any "blind time" your sensor has. A Shelly BLU Motion, for example, has a configurable 30 to 600 s blind time (60 s by default) before it reports motion as cleared.
- Button blueprints trigger on the `event_type` attribute (`press` by default). For BTHome buttons the types are `press`, `double_press`, `triple_press`, and `long_press`. Slow presses register as `long_press`, so they are ignored unless you change the input.
