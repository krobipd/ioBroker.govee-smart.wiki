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

A typical sensor or appliance lands under `devices.<sku>_<id>` with these channels:

```
devices.h5179_aabb.
├── info.name / .model / .serial / .online
├── control.power / .targetTemperature / .workMode / …  (only what the device actually exposes)
├── sensor.temperature / .humidity / .battery / .co2   (only when the device reports them)
├── events.lack_water / .ice_full / .body_appeared / …  (only when the device sends them)
└── diag.export / .result / .tier   (self-service diagnostics — paste diag.result in a GitHub issue)
```

Channels that don't apply to a given device are simply not created — no empty `events/` channel on a thermometer. The full layout for every device type lives on the [State tree](State-Tree) page.

`info.online` reflects what App-API and OpenAPI-MQTT report about the device. From v2.1.0 it tracks both channels — readings keep updating only while `info.online` is `true`. While the adapter itself is stopped, every device is marked offline regardless — see [Behavior](Behavior#what-happens-when-the-adapter-is-stopped).

## How updates arrive

| Channel | Cadence | Example |
|---|---|---|
| **App API poll** | every 2 minutes | H5179 thermometer temperature/humidity/battery |
| **OpenAPI MQTT push** | instant when connected | "no water in tank" event from a humidifier |
| **Cloud REST poll** | on demand (state-write fallback) | sending a heater target-temperature command |

The two-minute App-API poll is fixed. If you want faster sensor updates, OpenAPI MQTT delivers events — but Govee only pushes events for *change* of state, not periodic readings.

## Connection state

Two info states tell you what is currently working:

- `info.openapiMqttConnected` — boolean, true when the OpenAPI MQTT broker is connected. Required for push events. Independent of the AWS IoT MQTT used for lights.
- `info.connection` — overall adapter health.

## My device shows up but the values look wrong

1. Set `diag.export` to `true` on the device. The result lands in `diag.result` as JSON.
2. Open a [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues), paste the JSON, describe the symptom.
3. If a quirk fix lands in `devices.json`, the next adapter release activates it for everyone.

For SKUs that show ⚪ on the [Devices](Devices) page, also flip the **"Enable experimental device support"** checkbox in the adapter config — that activates per-SKU corrections for unconfirmed models.

## My device isn't supported

Open a GitHub Issue with the diagnostics JSON. The adapter is capability-driven, so most Govee WiFi devices work out of the box even before they are listed in `devices.json`. The Devices page just records who has confirmed what.
