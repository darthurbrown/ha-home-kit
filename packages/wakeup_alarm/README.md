# Wake-up alarm package

A complete bedroom alarm for Home Assistant and a Sonos speaker. It runs from helpers you can edit on any dashboard, so changing times, volume, or music never means editing YAML.

**Features**

- Separate **weekday** and **weekend** times.
- **Fade-in**: the speaker volume climbs from a start level (default 8%) to a final level (default 20%) over two minutes, and optional bedroom lights ramp from 1% up while it does. A short spoken greeting plays at the end.
- **Skip tomorrow**: one switch skips the next alarm, then clears itself. The schedule is untouched.
- **Tomorrow Only**: a one-time alarm at its own time (for an early flight, say). It replaces the regular alarm for the next occurrence of that time and turns itself off afterward, so the regular alarm doesn't also ring.
- **Stop and Snooze** from three places: scripts (for dashboard buttons), buttons on the phone notification (they work only while the alarm is ringing or snoozed), and pausing the speaker, which counts as a snooze.
- **Auto-reset**: the "ringing" flag clears after 30 minutes so other automations don't think the alarm is still going.

> Screenshots: _placeholder, add your own captures of your alarm page_

## Files

- [`wakeup_alarm.yaml`](wakeup_alarm.yaml): helpers, scripts, and automations in one Home Assistant package.
- [`../../dashboards/cards/alarm_stop.yaml`](../../dashboards/cards/alarm_stop.yaml) and [`alarm_snooze.yaml`](../../dashboards/cards/alarm_snooze.yaml): big Stop/Snooze buttons that appear only while ringing.
- [`dashboard_example.yaml`](dashboard_example.yaml): a plain entities card for the alarm controls.

## Requirements

- Home Assistant with the **Sonos** integration (the script uses `media_player.play_media` with a Sonos favorite).
- The **Companion app** on a phone for the notification Stop/Snooze buttons (optional).
- A text-to-speech engine for the greeting (optional).

## Install

1. Enable packages in `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. Copy `wakeup_alarm.yaml` into `config/packages/`.
3. Replace the placeholders:

   | Placeholder | Replace with |
   |---|---|
   | `media_player.bedroom_speaker` | your Sonos speaker (appears in the scripts and two automations; find/replace the whole file) |
   | `light.bedroom_lamp_left`, `light.bedroom_lamp_right` | lights for the sunrise ramp, or set `lights: []` to skip |
   | `notify.mobile_app_your_phone` | your phone's notify service |
   | `tts.your_tts_engine` | your TTS entity, or `""` for no greeting |
   | `Your Sonos Favorite` | the name of a Sonos favorite (or leave the helper empty for no music) |

4. Check configuration and restart Home Assistant.
5. Turn on **Wake-up Alarm Enabled**, set the times, and use **Wake-up Alarm Test** (with the volume low) to try it.

## Choosing the music

`input_text.wakeup_alarm_music` accepts:

- a Sonos favorite name (for example `Morning Playlist`),
- a Sonos favorite id that starts with `FV:` (played as `favorite_item_id`),
- a stream or media URL (`http://`, `https://`, `x-...`), or a `media-source://` id.

Shuffle is turned on after the music starts. Empty means no music (greeting only).

## How the fade works

The `wakeup_alarm` script sets the volume to the start level, starts the music, and then repeats `fade_steps` times (default 12) every `fade_step_seconds` (default 10): set the volume to `start + (final - start) * step / steps`, and raise the lights to `light_end_pct` (default 70). Change those variables at the top of the script for a longer or shorter fade.

## Skip tomorrow vs Tomorrow Only

- To skip one morning, turn on **Skip Tomorrow**. Don't turn the daily alarm off.
- For a one-time early alarm, set **Tomorrow Only Time** and turn on **Tomorrow Only**. Don't change the weekday or weekend time.

## Away or vacation

The package doesn't know whether you're home. To keep it quiet when you're away, add a state condition (your `person` entity is `home`, or a vacation helper is `off`) in front of each `script.wakeup_alarm` call in the `Wake-up Alarm` automation.

## What was left out

The original also speaks a household status in the greeting (battery level and inverter state) and has a morning "brief". Those depend on specific hardware and are not part of this package. Add your own lines to the `greeting` variable if you want them.
