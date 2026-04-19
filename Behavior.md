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

After that, restarts are fast because everything is cached locally. You'll only see full Cloud traffic again after 14 days without a device sighting (stale-cache pruning) or after a version bump.

## Why some actions feel fast, others slow

- **LAN commands** (power, brightness, color, local snapshot restore, segments): under 50 ms, usually instant
- **Scenes / music / Cloud snapshots activated via BLE-over-LAN**: still fast, about 100 ms
- **Cloud REST fallback** (only used when LAN fails): several hundred ms, may be rate-limited

The adapter always picks the fastest available channel. If a command takes a moment, it usually means LAN was unreachable and Cloud kicked in.

## Status updates

- **With email and password:** real-time push via MQTT, instant reflection in ioBroker
- **Without MQTT:** you only see the values the adapter *writes* — if you change something via the Govee app or a physical remote, ioBroker won't notice until the next LAN poll

## When something looks wrong

### Something unexpected is happening

Each device has an **`info.diagnostics_export`** button. Pressing it writes a structured JSON snapshot into `info.diagnostics_result` with everything needed to diagnose problems: capabilities, scenes, state, applied quirks.

Open a [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues), paste the JSON, describe the problem. That usually solves it.

### Common quick checks

| Symptom | First thing to check |
|---|---|
| No devices found | LAN enabled in the Govee Home app, correct network interface in adapter settings |
| Scenes dropdown empty | API key entered, adapter restarted once after entering it |
| Segment colors don't change | API key present, device shows `info.online = true`, device supports segments |
| Group only toggles power | Email and password set (needed for full group control) |
| Status doesn't update | Email and password set for MQTT, or accept that without MQTT only adapter-initiated changes are reflected |

### Wrong color temperature range or broken metadata

Some device models return wrong metadata via the Cloud. The adapter has built-in corrections for known cases. If you find a new one, you can add a **community quirk** (a JSON file in `/opt/iobroker/iobroker-data/govee-smart.0/community-quirks.json`). The [README](https://github.com/krobipd/ioBroker.govee-smart#community-quirks) has the format. Reporting via GitHub Issue (with diagnostics export) is usually the better route — built-in quirks help everyone.
