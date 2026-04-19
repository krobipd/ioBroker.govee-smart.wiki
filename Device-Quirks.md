**English** | [Deutsch](Geraete-Korrekturen)

# Device Quirks

Not all Govee devices tell the truth about themselves. A "quirk" is a per-SKU correction that patches wrong metadata before the adapter builds the state tree for the device. You almost never need to touch this page — the adapter ships with corrections for the cases the community has already reported. But when you hit a new one, this is how you fix it yourself without waiting for a release.

## What actually goes wrong

Two kinds of bad data from Govee's APIs show up often enough to matter:

**Wrong color-temperature range.** The platform API likes to claim a bulb supports `2000–9000 K`. Real devices usually cover `2700–6500 K` or similar. Without a correction you get a slider whose edges the device silently ignores (or, worse, clips to the nearest real value so "6800 K" and "8000 K" look identical).

**Broken platform metadata.** For some SKUs the Cloud API returns a result that parses but is garbage — capability lists that don't match the device, zero segments on a segment-capable strip, scene arrays pointing nowhere. Cleaner to skip the Cloud API entirely for these and treat them as LAN-only.

## Built-in quirks (shipped with the adapter)

| SKU | Kind | Correction |
|---|---|---|
| H60A1 | `colorTempRange` | 2200–6500 K |
| H6022 | `colorTempRange` | 2700–6500 K |
| H6003 | `brokenPlatformApi` | Skip Cloud API |
| H6053 | `brokenPlatformApi` | Skip Cloud API |
| H6102 | `brokenPlatformApi` | Skip Cloud API |
| H6119 | `brokenPlatformApi` | Skip Cloud API |
| H6141 | `brokenPlatformApi` | Skip Cloud API |
| H6159 | `brokenPlatformApi` | Skip Cloud API |
| H617C | `brokenPlatformApi` | Skip Cloud API |
| H617E | `brokenPlatformApi` | Skip Cloud API |
| H617F | `brokenPlatformApi` | Skip Cloud API |

These apply automatically — nothing to configure. The list grows with every release as new reports come in.

## Do you need a community quirk?

Signs that a device might benefit from one:

- The **color-temperature slider** has a range that feels obviously wrong (e.g., `2000–9000 K` for a regular bulb) and setting the edges doesn't change the visible color
- Scenes or segments on a specific SKU never appear in the state tree even though the device supports them on the Govee Home app
- `info.diagnostics_result` for the device shows suspicious capability data

If none of that describes your situation, you don't need this page.

## Adding your own quirk

### Where the file goes

A plain JSON file in the adapter's data directory:

```
/opt/iobroker/iobroker-data/govee-smart.0/community-quirks.json
```

That directory survives adapter updates and is separate from `node_modules`. A template with an empty `quirks` object ships in the adapter package — you can copy that or create the file from scratch.

### Format

```json
{
  "version": 1,
  "quirks": {
    "H6ABC": { "colorTempRange": { "min": 2700, "max": 6500 } },
    "H6DEF": { "brokenPlatformApi": true }
  }
}
```

- Keys under `quirks` are **Govee SKU codes** — the `H...` on the device or the box
- SKU matching is **case-insensitive** (`h6022` and `H6022` are the same)
- `version` is informational (bump it when you edit the file, mainly for your own tracking)

### Available options

| Option | Type | What it does |
|---|---|---|
| `colorTempRange` | `{ min, max }` in Kelvin | Replace the color-temperature range reported by the API. Also affects the state's `min`/`max` metadata so vis / admin sliders render correctly. |
| `brokenPlatformApi` | `boolean` | If `true`, the adapter skips the platform API for this SKU entirely. The device still works — it's just discovered via LAN and controlled directly, without Cloud-side capabilities, scenes or snapshots. |

Community entries **override** built-in quirks for the same SKU. If you need to *disable* a built-in quirk, add the SKU with an empty object `{}`.

### Applying changes

The file is read once on adapter startup. After editing, restart the `govee-smart` adapter instance — the corrections apply on the next device discovery pass.

### Validation failures

If the JSON is malformed, the adapter logs the parse error at `info` level and continues with built-in quirks only. It never crashes because of this file. To debug:

1. Set the adapter's log level to `debug` via ioBroker Admin
2. Restart the instance
3. Look for `Loaded N community quirks` or a parse error in the log

## Reporting a new case

Built-in quirks help everyone — they ship with the adapter and don't require every user to maintain their own file. If you've confirmed a correction works for a specific SKU, please open an issue so it can become a built-in.

**What to include:**

1. Open ioBroker Objects, find the affected device
2. Press **`info.diagnostics_export`** on that device
3. Copy the full JSON from **`info.diagnostics_result`** (read-only string state)
4. Open a [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues)
5. Paste the JSON, say what's wrong (observed vs. expected) and which `community-quirks.json` entry fixed it for you

The diagnostics export already contains everything needed — SKU, raw capabilities, applied quirks, device state. That's enough to ship a built-in quirk in the next release.
