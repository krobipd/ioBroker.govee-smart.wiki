**English** | [Deutsch](Datenpunkte)

# State tree

Quick map of which datapoints land where. The adapter creates only the channels and states a given device actually supports — a thermometer doesn't get a `control` channel, a light doesn't get `sensor`. So the tree below is the **maximum** layout; your instance will be a subset.

## Adapter root

```
govee-smart.0.
├── info.connection                  (the adapter works — true while at least one device answers; without devices: while the LAN listener is up)
├── info.mqttConnected               (AWS IoT MQTT — status push for lights)
├── info.cloudConnected              (Cloud REST API — capabilities, scenes, fallback control)
├── info.openapiMqttConnected        (OpenAPI MQTT — push events for sensors/appliances)
├── info.devicesTotal                (how many devices the adapter knows)
├── info.devicesOnline               (how many of them are reachable right now)
├── info.devicesAllOnline            (true only while every known device is reachable)
├── info.verificationPending         (true while Govee is waiting for a verification code)
├── info.manualSyncDevices         (button — write `true` to pull a fresh device list from Govee)
├── devices.<sku-shortid>.…          (one folder per device, see below)
└── groups.…                         (Govee Home app groups, only when MQTT credentials are present)
```

`<sku-shortid>` is the Govee product code, a hyphen and the last four characters of the device id, e.g. `h61be-1d6f` (since v3.0.0; up to v2.41.0 with an underscore — the first start of v3.0.0 moves every tree once, with values, recording settings, rooms, functions and aliases). Should two devices of one model end in the same four characters, the second one gets its whole device id. Folder ids are stable; a rename in the Govee Home app changes the display name of the device — `info.name` and the device object itself — never the folder id. Since v2.38.0 that also reaches a device you already have: the app name is the adapter's name for the device, so renaming the device in the ioBroker object tree is reset at the next start. Rename it in the Govee Home app, or give the datapoint an alias under `0_userdata`.

### The three summary datapoints

`devicesTotal` / `devicesOnline` / `devicesAllOnline` save you from opening every device folder just to see whether something dropped out, and give an automation one datapoint to watch ("tell me when not everything is reachable"). They are recalculated in the same 20-second round that re-evaluates each device's own `info.online`, so the summary can never disagree with the individual markers.

Two details worth knowing:

- Only real devices count. Govee Home app **groups** carry the same `info.online` marker but are not physical devices, so they are left out — otherwise the number would be higher than what you actually own.
- When the adapter stops, `devicesOnline` goes to `0` and `devicesAllOnline` to `false`, but **`devicesTotal` stays**: how many devices exist doesn't change just because nobody is looking.

## Lights

```
devices.h61be-1d6f.
├── info.name / .model / .serial / .ip
├── info.online / .type
├── info.tier                        (catalogue status of the model — see "Trust tier" below)
├── control.power / .brightness / .color_rgb / .color_temperature
├── control.gradient_toggle          (only for devices that support it)
├── control.dream_view_toggle        (only for devices with Govee's DreamView)
├── control.nightlight_toggle        (only for devices with a night light)
├── control.nightlight_scene         (night-light scene — dropdown, same devices)
├── control.scene                    (the model's preset scenes — dropdown, only where Govee reports them)
├── control.main_light_toggle / .background_light_toggle   (combination lights, e.g. a ceiling-fan light)
├── control.pillar_light_toggle / .base_light_toggle       (floor lamps with two lit parts)
├── control.fan_toggle / .fan_speed_mode / .reverse_airflow_toggle   (the fan half of a ceiling-fan light)
├── scenes.light_scene               (Govee preset scenes — dropdown)
├── scenes.diy_scene                 (your DIY scenes from the Govee Home app)
├── scenes.scene_speed               (only when at least one scene supports speed)
├── music.music_mode                 (Energic / Spectrum / Rolling / Rhythm)
├── music.music_sensitivity / .music_auto_color
├── snapshots.snapshot_cloud         (Govee Home app snapshots)
├── snapshots.snapshot_local         (snapshots saved by this adapter)
├── snapshots.snapshot_save / .snapshot_delete   (write a name to save/delete a local snapshot)
├── snapshots.refresh_cloud          (write `true` to re-fetch scenes/snapshots/libraries from the Govee Cloud)
├── laser.power / .brightness / .pattern_red / .pattern_green / .pattern_blue   (H7073 projector, needs a Govee account)
├── laser.breathing / .breathing_speed / .orbit / .orbit_speed
├── aurora.power / .brightness / .flow_speed
├── aurora.colors / .color_change / .color_change_speed   (one to eight colours as #rrggbb, separated by commas)
└── segments.count / .command        (per-segment color and brightness, see Segments page)
    └── segments.0 / .1 / …          (one channel per segment, with .color and .brightness)
```

## Sensors and appliances

```
devices.h5179-3c1b.
├── info.name / .model / .serial / .online
├── info.gateway                                          (only for sensors that talk through a Govee gateway — shows the gateway instead of an empty IP field)
├── info.tier                                             (catalogue status of the model, as for lights)
├── control.power / .target_temperature / .humidity / .work_mode / .mode_value / …   (only what the device exposes)
├── control.oscillation_toggle                            (fans that can swivel)
├── control.warm_mist_toggle                              (humidifiers that heat the water before misting)
├── sensor.temperature / .humidity / .battery / .co2      (only when the device reports them)
├── sensor.air_quality / .filter_life_time                (air purifiers)
└── events.lack_water_event / .ice_full_event / .body_appeared_event / …   (only for devices that emit these)
```

Sensors and appliances have no LAN protocol — readings come from the App API every 2 minutes, events from the OpenAPI MQTT broker (instant when connected).

## Groups

```
groups.
├── info.online                      (true while the Cloud channel is up)
└── basegroup-1311.
    ├── info.online                  (true while every member is reachable)
    ├── info.name / .members / .membersUnreachable
    ├── control.power / .brightness / .color_rgb / .color_temperature   (fan-out to members)
    ├── scenes.light_scene           (intersection across members)
    └── music.music_mode             (intersection across members)
```

`basegroup-<id>` is a Govee Home app group. The adapter computes the capability intersection of the members and only exposes states that all members support — no half-broken commands.

## Conventions

- **Hot path** (`power`, `brightness`, `color_rgb`, `color_temperature`) goes via LAN whenever LAN is reachable.
- **Colour mode:** a light is either in colour mode or in colour-temperature mode, and it says which. In colour mode `color_rgb` carries the colour and `color_temperature` is empty (`null`); in colour-temperature mode it is the other way round. Some models set a colour temperature through the Govee app as a white colour — the adapter recognises those whites and then fills both.
- **Cloud-only** datapoints fall back to Cloud REST when LAN doesn't have the capability (scenes activated locally where possible, see [Scenes and Snapshots](Scenes-and-Snapshots)).
- **Sensor and event** datapoints are read-only — writes are ignored.
- **Empty channels** are pruned automatically. If you don't see `scenes/`, your device doesn't expose scene capabilities to the Cloud.

## Trust tier and diagnostics report

Each device shows the catalogue status of its model in its `info` channel:

| Datapoint           | Type     | What it does                                                                                          |
|---------------------|----------|-------------------------------------------------------------------------------------------------------|
| `info.tier`         | string   | Whether your model is `verified` / `reported` / `seed` / `unknown` (see table below).                  |

> *Moved in v3.3.0.* Until v3.2.1 the status stood as `diag.tier` in a `diag` channel of its own. The first
> start of v3.3.0 moves it to `info.tier` — its recording, aliases, rooms and functions go along — and
> removes the `diag` channel. Scripts that read `diag.tier` need adjusting.

**The report is a download, never a datapoint** — since v3.2.0 not even the time of the last report
is written (`diag.lastExport` is removed at the first start). The adapter's
**Expert** tab is the only way to ask for one: press **Diagnostics**, pick the device, press the
button, and your browser saves the file. Then attach that file to a GitHub issue; the device-support
form asks for exactly it. Nothing is kept in the instance: since v2.37.0 the adapter stores no copy of a
report (v2.29.0–v2.36.0 also wrote each one into a `diagnostics` folder at the top of the object
tree; that folder and its files are removed at the first start of v2.37.0).

The per-device `diag.export` button is gone in v2.31.0 — it was the long way round to the same file
(flip a state, then go find it), and it could only report a failure to the log. Upgraded
installations have it removed automatically.

The report contains the device's features and current values, its real datapoints with type and
role, recent activity, what your last commands actually did, the last responses Govee sent
(including errors), and which ioBroker this is running on. It is written so that one attached file
is enough to track a problem down or add a new model — nobody needs access to your ioBroker.

**It is pseudonymised.** IP addresses (also the number form Govee uses for a device's LAN address),
mail addresses, device and group names, your own snapshot and DIY scene names, Wi-Fi network names,
Govee account topics and hardware ids are replaced by stable markers (`address-1`, `name-1`, `wifi-1`,
`GA/topic-1`, `mac-1`, …); Govee's own scene names stay readable. Credentials are removed entirely, not
marked. The same real value always maps to the same marker *inside one file*, so the report stays
followable; markers are **not** comparable between two files.

> *Changed in v2.29.0.* `diag.result` held the whole report as text — around 68,000 characters, past
> GitHub's limit for an issue body, so it no longer fitted where it was meant to go. The datapoint is
> removed automatically on first start after the update. Scripts that read it need adjusting.

> *Renamed in v2.1.1.* Earlier installs had `info.diagnostics_export` / `info.diagnostics_result` / `info.diagnostics_tier`. The adapter cleans up the old datapoints on first start.

### Tier labels (info.tier)

| Tier         | Meaning                                                                 |
|--------------|-------------------------------------------------------------------------|
| **verified** | Confirmed on real hardware.                                             |
| **reported** | Community-reported, treated as verified.                                |
| **seed**     | Untested. Corrections the catalogue carries for the model apply anyway. Export a report in the Expert tab and attach the file to a GitHub issue so the model can be promoted. |
| **unknown**  | The SKU isn't in the catalogue yet. Export a report in the Expert tab (Diagnostics) and attach the file to a GitHub issue. |
