**English** | [Deutsch](Szenen-und-Snapshots)

# Scenes and Snapshots

> *This page is for **Govee lights**. Sensors and appliances don't have scenes — see [Sensors and Appliances](Sensors-and-Appliances).*

## Scenes

### Where scenes come from

The `scenes.light_scene` dropdown lists every scene available for *this specific device model*. The list comes from the **Govee Cloud API**, so you need an **API key** for it to populate. Once loaded, the list is cached locally — zero Cloud calls on later starts.

For devices with segments (most LED strips) activation is **local** over LAN — fast and offline-capable after the first load. For bulbs, Curtain Lights, Christmas Strings and other pixel-matrix devices, complex animated scenes fall back to the Cloud — same result, just a 2–5 s delay on the first activation. These models need commands that only work via Cloud, so the adapter routes them through the Cloud directly (configured per-SKU in `devices.json`).

### Why the dropdown can be empty

- **No API key** — the list needs the Cloud, even though activation doesn't
- **First Cloud load failed** (rate limit, network hiccup) — restart the adapter, it retries
- **Device genuinely has no scenes** — some models don't

The dropdown itself is created from the device's Cloud capabilities, so it appears from the first start with `"---"` while the scene list loads in the background — no need to restart the adapter to make it show up.

### Scene variants (A, B, C, D)

Many scenes come in multiple visual versions. The adapter lists each variant separately: `"Aurora-A"`, `"Aurora-B"` and so on. Pick the one you like.

### Scene speed

Some scenes support speed adjustment. For those, a **`scenes.scene_speed`** slider appears (0 = slowest, higher = faster).

**Important:** Setting the speed does *not* change the currently running scene. Set the speed first, then re-select the scene in the dropdown — the speed applies on the next activation.

### DIY scenes

User-created scenes from the Govee Home app show up in the separate **`scenes.diy_scene`** dropdown. Same rules: loaded from Cloud, activated locally.

## Music mode

Music mode is another light mode — selecting it resets the scene dropdown, just like switching between scenes and snapshots. Activated via `music.music_mode`, the device listens through its built-in microphone.

| State | What it does |
|---|---|
| `music_mode` | Which effect (Energic, Spectrum, Rolling, Rhythm, ...) |
| `music_sensitivity` | Microphone sensitivity 0–100 |
| `music_auto_color` | Automatic color cycling on/off |

## Dropdown reset

A light can only be in **one mode at a time**. Switching modes snaps the other dropdowns back to `"---"`:

- Selecting a **scene** resets music and both snapshot dropdowns
- Selecting a **music mode** resets scenes and snapshots
- Changing **color or color temperature** resets all mode dropdowns
- **Turning the device off** (via ioBroker or the Govee Home app) resets every mode dropdown — a device that's off isn't playing Aurora-A

`"---"` in a dropdown means "that mode is not currently active". It's status, not a bug.

## Snapshots — the two kinds

There are **two different** snapshot systems in the state tree, and they are **not the same thing**. This is the single biggest confusion, so here's the short version:

| Type | Datapoint | Created where | Captures |
|---|---|---|---|
| **Cloud snapshot** | `snapshots.snapshot_cloud` | In the Govee Home app | Full state incl. scenes, effects, segments |
| **Local snapshot** | `snapshots.snapshot_local` | By this adapter | Visible state (power, brightness, color, per-segment colors) |

### Cloud snapshots

Those "save current state" buttons in the Govee Home app? Those are what end up in `snapshots.snapshot_cloud`. You create them in the app, this adapter lists them, selecting one replays that state on the device.

- **Requires:** API key (the list comes from Cloud)
- **Activation:** Locally over LAN when possible, Cloud fallback otherwise
- **You cannot create or delete Cloud snapshots from ioBroker** — that is app-only
- **New snapshot in the Govee Home app?** Write `true` to `devices.<sku_shortid>.snapshots.refresh_cloud` — the adapter re-fetches scene and snapshot lists *plus* the scene/music/DIY libraries for that specific device, so newly rolled-out Govee scenes and snapshots show up too without a restart

### Local snapshots

Local snapshots are created and managed by *this adapter*. They live on your ioBroker server, independent of the Govee Cloud.

**Stored with the device, included in `iob backup` / BackItUp.** Since v2.37.0 a device's local snapshots live on its own device object (`govee-smart.0.devices.<sku_shortid>`, field `native.localSnapshots`) — where the device goes, its snapshots go, and the standard ioBroker backup (`iob backup`) and BackItUp pack them up with every other object. v2.11.0–v2.36.0 kept them as files in a `snapshots` folder at the top of the object tree, and versions before v2.11.0 under `iobroker-data/govee-smart.0/snapshots/` outside the backup scope; the first start of v2.37.0 carries whatever it finds in either place over to the device objects and removes the folder (log line `Local snapshots moved into their device objects ...`).

**Four datapoints work together:**

| Datapoint | Write | What happens |
|---|---|---|
| `snapshots.snapshot_save` | String, e.g., `"Evening Warm"` | Adapter grabs the current state and saves it under that name |
| `snapshots.snapshot_local` | Dropdown | Selecting a name restores that state |
| `snapshots.snapshot_delete` | String with the name | Adapter removes that local snapshot |
| `snapshots.snapshot_cloud` | Dropdown | Unrelated — that's the **Cloud** dropdown |

**Workflow example — save a look you like:**

1. Set up your lights the way you want them (brightness, color, segment colors)
2. In ioBroker Objects, write `"Evening Warm"` into `snapshots.snapshot_save`
3. The new name shows up in `snapshots.snapshot_local`
4. Select it later to restore that state

**What local snapshots save:**

- Power on/off
- Brightness
- Color (RGB)
- Color temperature
- Per-segment color and brightness

**What they don't save:**

- Scenes / DIY scenes (those are modes, not colors)
- Music mode
- Gradient toggle

If you want to save a *scene* for quick recall, use a **Cloud snapshot** — create it in the Govee Home app. Local snapshots capture the **visible color state** you can build with LAN commands.
