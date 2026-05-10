**English** | [Deutsch](Datenpunkte)

# State tree

Quick map of which datapoints land where. The adapter creates only the channels and states a given device actually supports — a thermometer doesn't get a `control` channel, a light doesn't get `sensor`. So the tree below is the **maximum** layout; your instance will be a subset.

## Adapter root

```
govee-smart.0.
├── info.connection                  (overall adapter health — true once all configured channels are up)
├── info.mqttConnected               (AWS IoT MQTT — status push for lights)
├── info.cloudConnected              (Cloud REST API — capabilities, scenes, fallback control)
├── info.openapiMqttConnected        (OpenAPI MQTT — push events for sensors/appliances)
├── info.wizardStatus                (text status of the segment-detection wizard while it runs)
├── info.appVersionDrift             (live Govee-app version vs. adapter constant: "current" / "minor drift" / "STALE")
├── devices.<sku_shortid>.…          (one folder per device, see below)
└── groups.…                         (Govee Home app groups, only when MQTT credentials are present)
```

> Internal-only states (`info.mqttCredentials`, `info.legacyMqttCleaned`) are not user-facing — they hold encrypted MQTT bundles and a one-time migration marker.

`<sku_shortid>` is the Govee product code plus the last four hex characters of the device id, e.g. `h61be_1d6f`. Folder ids are stable; renames in the Govee Home app only update `info.name`.

## Lights

```
devices.h61be_1d6f.
├── info.name / .model / .serial / .ip
├── info.online / .type
├── control.power / .brightness / .colorRgb / .colorTemperature
├── control.gradient_toggle          (only for devices that support it)
├── scenes.light_scene               (Govee preset scenes — dropdown)
├── scenes.diy_scene                 (your DIY scenes from the Govee Home app)
├── scenes.scene_speed               (only when at least one scene supports speed)
├── music.music_mode                 (Energic / Spectrum / Rolling / Rhythm)
├── music.music_sensitivity / .music_auto_color
├── snapshots.snapshot_cloud         (Govee Home app snapshots)
├── snapshots.snapshot_local         (snapshots saved by this adapter)
├── snapshots.snapshot_save / .snapshot_delete   (write a name to save/delete a local snapshot)
├── snapshots.refresh_cloud          (write `true` to re-fetch scenes/snapshots/libraries from the Govee Cloud)
├── segments.count / .command        (per-segment color and brightness, see Segments page)
│   └── segments.0 / .1 / …          (one channel per segment, with .color and .brightness)
└── diag.export / .result / .tier    (self-service diagnostics — see "Diagnostics channel" below)
```

## Sensors and appliances

```
devices.h5179_3c1b.
├── info.name / .model / .serial / .online
├── control.power / .targetTemperature / .workMode / …    (only what the device exposes)
├── sensor.temperature / .humidity / .battery             (only when the device reports them)
├── events.lackWater / .iceFull / .bodyAppeared / …       (only for devices that emit these)
└── diag.export / .result / .tier                          (same diagnostics channel as lights)
```

Sensors and appliances have no LAN protocol — readings come from the App API every 2 minutes, events from the OpenAPI MQTT broker (instant when connected).

## Groups

```
groups.
├── info.online                      (true while the Cloud channel is up)
└── basegroup_1311.
    ├── info.name / .members / .membersUnreachable
    ├── control.power / .brightness / .colorRgb / .colorTemperature   (fan-out to members)
    ├── scenes.light_scene           (intersection across members)
    └── music.music_mode             (intersection across members)
```

`basegroup_<id>` is a Govee Home app group. The adapter computes the capability intersection of the members and only exposes states that all members support — no half-broken commands.

## Conventions

- **Hot path** (`power`, `brightness`, `colorRgb`, `colorTemperature`) goes via LAN whenever LAN is reachable.
- **Cloud-only** datapoints fall back to Cloud REST when LAN doesn't have the capability (scenes activated locally where possible, see [Scenes and Snapshots](Scenes-and-Snapshots)).
- **Sensor and event** datapoints are read-only — writes are ignored.
- **Empty channels** are pruned automatically. If you don't see `scenes/`, your device doesn't expose scene capabilities to the Cloud.

## Diagnostics channel (diag/)

Each device has its own `diag/` subtree:

| Datapoint           | Type     | What it does                                                                                          |
|---------------------|----------|-------------------------------------------------------------------------------------------------------|
| `diag.export`       | button   | Write `true` to collect everything the adapter knows about this device into `diag.result`.            |
| `diag.result`       | JSON     | The collected snapshot — paste this into a GitHub issue when something looks wrong.                   |
| `diag.tier`         | string   | Whether your model is `verified` / `reported` / `seed` / `unknown` (see table below).                  |

The snapshot contains the device's features, current values, recent activity for that device, and the last few responses Govee actually sent (including any errors). Designed so that a single paste in a GitHub issue is enough to track down what went wrong — no need to share live access to your ioBroker.

> *Renamed in v2.1.1.* Earlier installs had `info.diagnostics_export` / `info.diagnostics_result` / `info.diagnostics_tier`. The adapter cleans up the old datapoints on first start.

### Tier labels (diag.tier)

| Tier         | Meaning                                                                 |
|--------------|-------------------------------------------------------------------------|
| **verified** | Confirmed on real hardware — full per-SKU corrections active.           |
| **reported** | Community-reported, treated as verified.                                |
| **seed**     | Beta. Per-SKU corrections only apply when **Enable experimental device support** is on in adapter settings. |
| **unknown**  | The SKU isn't in the catalogue yet. Set `diag.export` to `true` and post `diag.result` in a GitHub issue.   |
