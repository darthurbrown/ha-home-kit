# Making a Shelly BLU Motion reliable in Home Assistant

A Shelly BLU Motion is a battery sensor that only speaks Bluetooth Low Energy (BTHome). Home Assistant hears it through whatever Bluetooth receivers it has, and in a house with thick walls the receiver in the Home Assistant box is often the weakest link. This is what worked for a sensor in a bathroom a couple of rooms away from the server.

## The symptoms

- Motion shows up in the Shelly app but only some of it reaches Home Assistant.
- The sensor goes unavailable for stretches, or events arrive seconds late.
- Signal strength from the Home Assistant host's own adapter sits around -67 dBm or worse.

## Fix 1: add more passive scanners

Home Assistant's Bluetooth integration merges advertisements from every adapter and proxy it knows about, so more ears means fewer gaps. You don't have to buy anything if you already own Shelly Gen2+ devices:

1. Open the Shelly device in Home Assistant: Settings > Devices & services > Shelly > your device > **Configure**.
2. Set **Bluetooth scanner mode** to **Passive**. (The default is Disabled.) Passive is the right choice for a BLU sensor, since it only listens.
3. Check Settings > Devices & services > Bluetooth > Advertisement monitor, or the BTHome device's diagnostics, to see which scanner hears the sensor and how loud.

What we saw, as a guide: the host adapter at about -67 dBm, a mains plug about -52 to -56 dBm, and an energy meter in a plastic enclosure about -62 dBm. Pick scanners that are physically close to the sensor and not inside metal. A plastic DIN-rail enclosure is fine; a metal panel box will block the signal.

Caveats:

- A busy Wi-Fi plug that's also a Bluetooth scanner can drop its scanner or reboot. If a scanner flaps, enable a second one rather than relying on it. Leaving two scanners on costs nothing.

## Fix 2: a dedicated ESPHome Bluetooth proxy

If the sensor is still flaky, a $10 to $15 ESP32 board running the ESPHome Bluetooth proxy, placed near the sensor, is the cleanest answer. It's cheap, it sits in a place of your choosing, and it has a real antenna.

Example config for an M5Stack Atom Lite (adjust the board for yours):

```yaml
esphome:
  name: ble-proxy-bathroom

esp32:
  board: m5stack-atom
  framework:
    type: esp-idf

logger:
api:
  encryption:
    key: !secret api_key
ota:
  - platform: esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

esp32_ble_tracker:
  scan_parameters:
    active: true

bluetooth_proxy:
  active: true
```

Flash it from the ESPHome Device Builder (first time over USB), adopt it in Home Assistant, and give it a clear name. Home Assistant will start using it automatically. Put it where there is line of sight to the sensor, high up, and away from metal.

> Status note: the ESPHome proxy is the next step in the original setup. The passive Shelly scanners above are what has been run and measured so far.

## The encryption and firmware gotcha

BLU devices can broadcast **encrypted** BTHome data. Home Assistant can decode that only if it has the bind key; the simplest setup is **encryption off** in the Shelly app (Device > Security). Two things to know:

- **A firmware update can leave Home Assistant unable to read the sensor.** After one update (to 1.0.23), Home Assistant stopped reading it while the Shelly app still saw motion. The BTHome integration's diagnostics showed `decryption_failed`. The fix: open the sensor's **Security** screen in the Shelly app, confirm encryption is **off**, and wake the sensor with a motion or button press. Home Assistant picked it up again right away.
  **If the sensor goes quiet after any future firmware update, try this first.**
- If you do use encryption, copy the bind key into Home Assistant when you add the device, and re-check it after firmware updates.

## Updating the sensor firmware

The phone talks to the sensor directly over Bluetooth for updates:

- Stand next to the sensor. If the app says "Couldn't load data", short-press the button once (don't hold it, a long hold resets the device), then tap Update.
- Make sure the phone's Bluetooth permission is on for the Shelly app.

## Pairing tips

- To make the Shelly app find it, hold the button under the back cover for about 10 seconds. Then assign a gateway from the Shelly side.
- The sensor never shows up in the phone's own Bluetooth list, only inside the Shelly app.

## Using it in an automation

BTHome creates a motion `binary_sensor`, a battery sensor, and an illuminance sensor. Two things matter for lighting:

- The sensor has its own **blind time** (30 to 600 s, 60 s by default) after each trigger. It is added to any delay in your automation. Keep it short for a bathroom.
- Use the [room motion light blueprint](../blueprints/room_motion_light_day_night.yaml): it only turns off what motion turned on, uses a dimmer night brightness, and clears its flag if the light is turned off by hand.
