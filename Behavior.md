**English** | [Deutsch](Verhalten)

# Behavior

## Folder naming

Device folders use **`sku_shortid`** — for example `h61be_1d6f`. The human-readable name from the Govee Home app is stored in `common.name` and in `info.name`, but the folder id stays stable.

**Why:** Names in the Govee Home app can change. If the folder id changed with them, all your scripts and visualisations would break on every rename. The `sku_shortid` is rock-solid.

**How to navigate:** in ioBroker Objects, the human name is shown next to the folder — you don't have to memorise the id.

## Startup duration

First start after fresh install takes up to about a minute. The adapter is:

1. Scanning the LAN for devices
2. Authenticating with MQTT (if email+password given)
3. Pulling the device list and scene libraries from the Cloud (if API key given)

Restarts after that are fast because everything is cached locally.

## Why some actions feel fast, others slow

- **LAN commands** (power, brightness, color, local snapshot restore, segments): effectively instant
- **Scenes, music, Cloud snapshots**: activated locally over LAN, almost as fast
- **Cloud fallback** (only used when LAN fails): noticeably slower, may be rate-limited

The adapter always picks the fastest available channel. If a command takes a moment, it usually means LAN was unreachable and Cloud kicked in.

### Activating a scene while the device is off

Selecting a scene from the dropdown turns the LEDs on and starts the effect immediately. The `control.power` state can lag behind by a couple of seconds though — the device pushes its new power state via MQTT after the scene runs, not before. So the LEDs are already alive when the dropdown returned, but `control.power = true` may flip slightly later. Not a bug — that's the order Govee sends the events in.

## Status updates

For **lights:**
- **With email and password:** real-time push via AWS IoT MQTT, instant reflection in ioBroker
- **Without MQTT:** you only see the values the adapter *writes* — if you change something via the Govee app or a physical remote, ioBroker won't notice until the next LAN poll

For **sensors and appliances** (no LAN protocol):
- **App API poll** runs every 2 minutes for thermometer-style readings (temperature, humidity, battery)
- **OpenAPI MQTT** delivers events (lackWater, iceFull, bodyAppeared, …) instantly when the adapter is connected — see `info.openapiMqttConnected`

## When something looks wrong

### Something unexpected is happening

Each device has a **`diag.export`** state. Set it to `true` (open the state in ioBroker Objects → Edit → toggle the value to `true` → save) — the adapter writes a structured JSON snapshot into `diag.result` with everything needed to diagnose problems: capabilities, current state, recent log lines, MQTT packets, and a 3-entry response history per Cloud / App-API endpoint (success and failure). The button on the same row in the object browser does not trigger the action — you have to write the value.

Open a [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues), paste the JSON, describe the problem. That usually solves it.

### Common quick checks

| Symptom | First thing to check |
|---|---|
| No devices found | LAN enabled in the Govee Home app, correct network interface in adapter settings |
| Scenes dropdown empty | API key entered, adapter restarted once after entering it |
| Segment colors don't change | API key present, device shows `info.online = true`, device supports segments |
| Group only toggles power | Email and password set (needed for full group control) |
| Status doesn't update | Email and password set for MQTT, or accept that without MQTT only adapter-initiated changes are reflected |

### Cloud rate-limit ("rate-limited by Govee")

Govee limits the Cloud API to **10 calls/minute/device** and **10 000/day**. If the adapter trips the daily cap, the Cloud channel goes red and `info.cloudConnected` flips to `false` until the next UTC midnight; the adapter still works on LAN. The ready-summary then shows the concrete reason (`rate-limited by Govee — will retry`), not a generic Cloud error.

Writing `true` to `info.refresh_cloud_data` repeatedly is the most common trigger — that re-pulls the device list and a couple of libraries, ~5–7 Cloud calls per device per click. Hold off until the next day.

### App-version drift (`info.appVersionDrift`)

The adapter's undocumented App-API endpoints (scene/music/DIY libraries) need a current `GOVEE_APP_VERSION` header — Govee occasionally rolls out a new app and starts rejecting older headers a few weeks later. The adapter polls the iOS App Store once a day and writes one of three values into `info.appVersionDrift`:

| Value | Meaning |
|---|---|
| `current (live=X, local=X)` | Adapter constant matches the latest released app — nothing to do. |
| `minor drift (live=X, local=Y)` | App-Store is one or two minor versions ahead — endpoints still work for now. |
| `STALE (live=X, local=Y) — bump GOVEE_APP_VERSION` | App-Store is more than two minor versions ahead — open a GitHub issue or release a new adapter version. |

If you're not the adapter author, this state is information-only: open an issue with the `STALE` value and the bump goes into the next release.

### Wrong color temperature range or broken metadata

Some device models return wrong metadata via the Cloud. The adapter has built-in corrections for known cases. The Wiki page **[Devices](Devices)** lists every SKU and what corrections (if any) are applied. Each device's `diag.tier` state shows where it sits in that catalogue (`verified` / `reported` / `seed` / `unknown`) — see [State tree](State-Tree) for the full breakdown.

If your device shows the wrong color-temperature slider range, behaves oddly, or your model isn't in the list at all: set `diag.export` to `true`, copy `diag.result` into a [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues), and the next release can include a fix.
