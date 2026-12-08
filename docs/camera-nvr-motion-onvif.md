# Camera and NVR motion in Home Assistant via ONVIF

How to get motion events from IP cameras behind an NVR (an Amcrest/General NV4108 in this case) into Home Assistant, and how to tune the camera so the events are useful.

## 1. Add the NVR with the ONVIF integration

1. Give the NVR a fixed IP (a DHCP reservation) and, if you segment your network, put it with the cameras on their own VLAN. Home Assistant needs to reach it, and the cameras don't need the internet.
2. In the NVR's settings, make sure ONVIF is enabled and create a user for Home Assistant.
3. In Home Assistant: Settings > Devices & services > Add integration > **ONVIF**. Enter the NVR's address, the **ONVIF port** (80 on this NVR; many cameras use 80, 8080, or 2020), and the user you created.
4. The NVR appears as one device with entities per channel.

Add a second, separate integration (for example Amcrest or Generic Camera) only if you also want video in Home Assistant. This write-up is only about motion.

## 2. Pick the right motion entities

ONVIF exposes the NVR's event streams as binary sensors per channel. On this NVR the useful ones were:

- **Motion Alarm N** (the camera's own motion detection) and
- **Cell Motion Detection N** (the grid-based motion detector).

Rename the ones you use to something readable, and put the device in the right area, so automations and dashboards read well. For example, `binary_sensor.front_camera_motion`.

Behavior to design around: during sustained movement the NVR doesn't hold the sensor on. It **pulses on for about 10 seconds, then off for about 10 seconds**, repeating. A plain "motion off for 10 minutes" trigger therefore never fires reliably, and a simple off-timer flickers. The fix:

- Use an automation in `mode: restart` that, on every motion-on, restarts a `wait_for_trigger` for "motion off for X minutes". Each pulse restarts the wait, so the light stays on until motion has really stopped. This is exactly what the [motion light blueprint](../blueprints/motion_light_respect_manual.yaml) does.

## 3. Tune the camera so it doesn't fire at everything

Default motion settings are very sensitive: leaves, headlights, rain, and insects all count. Do this on the camera or NVR's own web interface (the exact menu names vary by firmware, look for the motion detection event settings):

1. **Draw the motion zone** over the area you care about (the walkway, the door), and leave out the street, trees, and neighbors' property.
2. Set **Sensitivity** and **Threshold**. **Sensitivity 60 and threshold 20** worked well here, as a starting point. Lower sensitivity ignores small changes, and a higher threshold requires more of the zone to change.
3. Turn **audio detection off** if the NVR has it, so noise doesn't create events.
4. **Walk-test**: stand in the zone and walk through it, then check the entity in Developer tools > States (or the Logbook). Walk the edge of the zone and just outside it. Adjust and repeat.
5. Check again after dark. Infrared and bugs are the usual night-time trouble.

Change one setting at a time and keep notes, so you can go back.

## 4. Use it

A common first automation is a porch light that comes on with motion after dark and goes off after the camera has been quiet for a while. Use the [motion light blueprint](../blueprints/motion_light_respect_manual.yaml); it also won't turn off a light you switched on yourself.
