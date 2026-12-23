**English** | [Deutsch](Sensoren-und-Appliances)

# Sensors and Appliances

This page covers everything **except lights** — Govee thermometers, heaters, kettles, ice makers, fans, humidifiers and the rest. For lights see the [Segments](Segments), [Scenes and Snapshots](Scenes-and-Snapshots) and [Groups](Groups) pages.

## What you need

| You give it | Sensor / appliance support |
|---|---|
| nothing | nothing — these devices have no LAN protocol |
| API key | full read access (capabilities, state, control commands), push events via OpenAPI MQTT |
| email + password | + thermometer readings via the App API (Govee's official API returns empty for thermometer SKUs) |

## State tree

A typical sensor or appliance lands under `devices.<sku>-<id>` with these channels:

```
devices.h5179-aabb.
├── info.name / .model / .serial / .online
├── info.tier                        (catalogue status of the model — report in the Expert tab)
├── control.power / .target_temperature / .work_mode / .mode_value / …  (only what the device actually exposes)
├── sensor.temperature / .humidity / .battery / .co2   (only when the device reports them)
└── events.lack_water_event / .ice_full_event / .body_appeared_event / .dirt_detected_event  (only when the device sends them)
```

Channels that don't apply to a given device are simply not created — no empty `events/` channel on a thermometer. The full layout for every device type lives on the [State tree](State-Tree) page.

**An event datapoint holds the last event the device reported.** Govee sends an event, not an all-clear: where the capability declares a clearing value (a presence sensor's "absent"), that value resets the datapoint; where it declares none (a humidifier's "lack of water"), the datapoint stays `true` until another source — the device's status push, the state query, the account list — reports otherwise. Until 2.39.x no event reached a datapoint at all.

**Heaters with an auto-stop setting** (the H7131 declares it) get `control.auto_stop` next to `control.target_temperature`: what the heater does at the target temperature — stop heating or keep it. Both datapoints send the same command, so changing one keeps the other.

**Mode and level belong together.** An appliance's mode lives in `control.work_mode`, its level in `control.mode_value`. Writing the level is enough — the adapter sends the matching mode along with it. What `mode_value` looks like depends on what the device reports: a dropdown when every level has its own name, a plain number when several modes share the same level numbers (kettles, some fans and humidifiers), and no datapoint at all when the device's modes have no levels. A mode that has no levels of its own — Auto on most air purifiers — is selected through `control.work_mode` directly.

Since v2.35.0 an appliance's values follow the device's own status report: the H7127 air purifier
sends its mode, level and filter life with every change — from the app, from ioBroker or from the
device itself — and the adapter decodes that report instead of asking the cloud. The cloud is asked
once at start, for the values the device has not reported yet (air quality among them, until a report
shows it changing). Other appliance models get this as soon as a diagnostics report shows their frames.

The same report carries the charge level of the H1741 battery table lamp (since v3.0.0), in
`sensor.battery`. Since v3.3.0 the datapoint shows the bars of the Govee app as 0, 25, 50, 75 or
100 percent; before that it carried the raw number, about 80 for a full battery. Once the lamp switches to its battery saver it stops reporting, and the
last level stays until the next report.

`info.online` reflects what Govee reports about the device — the account list, the device-state query at start, cloud events and the device's own status push. From v2.1.0 it tracks both channels — readings keep updating only while `info.online` is `true`. While the adapter itself is stopped, every device is marked offline regardless — see [Behavior](Behavior#what-happens-when-the-adapter-is-stopped).

## How updates arrive

| Channel | Cadence | Example |
|---|---|---|
| **App API poll** | every 2 minutes | H5179 thermometer temperature/humidity/battery |
| **OpenAPI MQTT push** | instant when connected | "no water in tank" event from a humidifier |
| **Cloud REST poll** | on demand (state-write fallback) | sending a heater target-temperature command |
| **Device status push** (account login) | instant, on every change — decoded per model, H7127 since v2.35.0, H1741 since v3.0.0, heaters, kettles, H5106 and H5140 since v3.3.0 | an air purifier's mode, level and filter life; a battery lamp's charge level; the measured temperature |

The two-minute App-API poll is fixed. If you want faster sensor updates, OpenAPI MQTT delivers events — but Govee only pushes events for *change* of state, not periodic readings.

## Devices behind a gateway

Battery-powered sensors and buttons (for example an H5109 pool thermometer, or an H5126 button) do
not talk to Wi-Fi themselves. They wake up, send over a short radio link to a Govee gateway — often a
small plug that stays powered — and go back to sleep. The gateway forwards everything to the cloud.

The adapter shows which gateway a device hangs off in `info.gateway`.

**What that means for reachability:** such a device cannot prove on its own that it is there, so
**its gateway decides whether it can be reachable at all**. If the gateway is unreachable, so is the
device. A working gateway alone is not enough to call the device reachable — a flat battery or a
device out of radio range stays silent while the gateway keeps reporting cheerfully. What still
proves the device itself is a fresh reading of its own, measured against how often that model
uploads.

## Connection state

Two info states tell you what is currently working:

- `info.openapiMqttConnected` — boolean, true when the OpenAPI MQTT broker is connected. Required for push events. Independent of the AWS IoT MQTT used for lights.
- `info.connection` — the adapter works: true while at least one device answers.

## My device shows up but the values look wrong

1. Open the adapter's **Expert** tab, press **Diagnostics**, pick the device and press the button — your browser saves a report file. The adapter keeps no copy.
2. Open a [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues), **attach the file**, describe the symptom. The report is pseudonymised — addresses, device names and Wi-Fi network names are replaced by markers, credentials are removed.
3. If a quirk fix lands in `devices.json`, the next adapter release activates it for everyone.

**Temperatures in °C or °F.** Since v3.3.0 every temperature stands in the unit set for the device in the Govee app, and the datapoint names that unit. While the setting is not known, it is °C. Change it in the app, and the value and the unit change with it within two minutes; the adapter has no setting of its own for this. The measured temperature (`sensor.temperature`) comes only with a Govee account: Govee's API sends a number without saying whether it is °C or °F. Without an account there is no such datapoint, humidity and CO₂ stay. Heaters, kettles, the H5106 and the H5140 report their temperature themselves, so it appears with their first report. A target temperature is read in the unit Govee names for it; if Govee names none, there is no `control.target_temperature`.

## Why appliance commands are limited

Govee's first API version gave an appliance **100 Cloud calls a day** — against 10,000 for the whole
account; the current documentation names no daily limit at all, neither withdrawn nor confirmed, so the
adapter keeps the old numbers until Govee's rate-limit headers show what applies. Appliances have no local path, so every single write is a cloud call. The adapter therefore keeps a
daily allowance per appliance (90, for margin). It never spends it on its own: there is no periodic
per-device poll. A script that writes to an appliance every few minutes can, though — at every five
minutes you are at 288 a day. If an appliance runs out, the log says so once and further commands
are skipped until Govee's daily reset.

## My device isn't supported

Open a GitHub Issue and attach a diagnostics report. The adapter is capability-driven, so most Govee WiFi devices work out of the box even before they are listed in `devices.json`. The Devices page just records who has confirmed what.
