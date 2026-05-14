**English** | [Deutsch](Geraete)

# Supported Devices

This list is generated from `devices.json` in the repository. Each entry represents a Govee model (SKU). Whether a device works for you depends on its status — see status meanings below.

## Status meanings

### ✅ Fully tested
Multiple verified user reports on file.

### 🟢 User-confirmed
One user has reported success with diagnostics. More tests welcome.

### ⚪ Experimental
Untested, no user reports yet.
Disabled by default — to try it, enable it in the adapter configuration.
Problems or missing functions are possible.

## Device list

### Lights (21)

| SKU | Govee name | Status | Since | Notes |
| --- | --- | --- | --- | --- |
| `H6003` | LED Bulb | ⚪ | v2.0.0 | |
| `H6022` | LED Bulb (RGBWW) | ⚪ | v2.0.0 | |
| `H6053` | LED Glide | ⚪ | v2.0.0 | |
| `H60A1` | LED Bulb | ⚪ | v2.0.0 | |
| `H6102` | LED Strip | ⚪ | v2.0.0 | |
| `H6119` | LED Strip | ⚪ | v2.0.0 | |
| `H612F` | RGBIC LED Strip | ✅ | v1.0.0 | |
| `H6141` | LED Strip | ⚪ | v2.0.0 | |
| `H6159` | LED Strip | ⚪ | v2.0.0 | |
| `H617C` | LED Strip | ⚪ | v2.0.0 | |
| `H617E` | LED Strip | ⚪ | v2.0.0 | |
| `H617F` | LED Strip | ⚪ | v2.0.0 | |
| `H618A` | RGBIC Strip Lights | ✅ | v1.0.0 | |
| `H61A8` | Outdoor Neon LED Strip 10m | ✅ | v2.5.2 | Snapshots use Cloud (v2.10.0) |
| `H61BA` | Glide Wall Light | ✅ | v1.0.0 | |
| `H61BC` | Glide Hexa Light Panels | ✅ | v1.0.0 | |
| `H61BE` | Glide Wall Light Wide | ✅ | v1.0.0 | |
| `H61D5` | LED Strip | ✅ | v2.1.2 | |
| `H70B3` | Curtain Lights | ✅ | v1.0.0 | Pixel matrix — snapshots + scenes use Cloud (v2.10.0) |
| `H70C5` | Christmas String Lights | ✅ | v1.0.0 | Pixel matrix — snapshots + scenes use Cloud (v2.10.0) |
| `H70D1` | Icicle Lights | ✅ | v1.0.0 | |

### Thermometers / Hygrometers (4)

| SKU | Govee name | Status | Since |
| --- | --- | --- | --- |
| `H5051` | Thermo-Hygrometer | ⚪ | v2.0.0 |
| `H5100` | Thermo-Hygrometer | ⚪ | v2.0.0 |
| `H5103` | Thermo-Hygrometer | ⚪ | v2.0.0 |
| `H5179` | Wifi Thermometer | ✅ | v2.0.0 |

### Heaters (9)

| SKU | Govee name | Status | Since |
| --- | --- | --- | --- |
| `H7130` | Smart Space Heater | ⚪ | v2.0.0 |
| `H7131` | Smart Space Heater (mit Nachtlicht) | ⚪ | v2.0.0 |
| `H7132` | Smart Space Heater | ⚪ | v2.0.0 |
| `H7133` | Smart Space Heater (mit Nachtlicht) | ⚪ | v2.0.0 |
| `H7134` | Smart Space Heater (mit Nachtlicht) | ⚪ | v2.0.0 |
| `H7135` | Smart Space Heater | ⚪ | v2.0.0 |
| `H713A` | Smart Space Heater | ⚪ | v2.0.0 |
| `H713B` | Smart Space Heater | ⚪ | v2.0.0 |
| `H7160` | Smart Space Heater | ⚪ | v2.0.0 |

### Kettles (3)

| SKU | Govee name | Status | Since |
| --- | --- | --- | --- |
| `H7170` | Smart Kettle | ⚪ | v2.0.0 |
| `H7171` | Smart Kettle (M1-M4) | ⚪ | v2.0.0 |
| `H7173` | Smart Kettle (Tea/Coffee/DIY) | ⚪ | v2.0.0 |

### Ice makers (1)

| SKU | Govee name | Status | Since |
| --- | --- | --- | --- |
| `H7172` | Smart Ice Maker | ⚪ | v2.0.0 |

## Your device shows ⚪? Here's how to help

We haven't tested your device ourselves yet. If you try it, you have
real data — and the adapter improves with every report.

### Enable

1. Open the adapter configuration (govee-smart in the ioBroker instance list)
2. Tick **"Experimentelle Geräte-Unterstützung aktivieren"**
   (label is German — "Enable experimental device support")
3. Save → adapter restarts
4. After 1–2 minutes: your device appears in the object browser under
   `govee-smart.0.devices.<sku>_<id>`
5. Try the functions (power, brightness, color, modes — whatever your
   device supports)

### Export data and share

Whether it works or not, please share a report.

1. Set `diag.export` of your device to `true`
2. Copy the contents of `diag.result` (JSON)
3. Open a GitHub issue:
   [New issue](https://github.com/krobipd/ioBroker.govee-smart/issues/new)
4. Describe briefly what you tried, what worked, what didn't. Attach
   or paste the JSON.

If you're comfortable with GitHub and want to propose a fix directly,
a pull request against `devices.json` is welcome — see
[CONTRIBUTING.md](https://github.com/krobipd/ioBroker.govee-smart/blob/main/CONTRIBUTING.md).

### What happens with your report

Once we have diagnostics from your device, it moves to 🟢 **User-confirmed**
in the next release — then it's directly usable for everyone without the
experimental toggle.

## Why "snapshots use Cloud" for some SKUs

A few Govee models have firmware that silently drops the LAN-bridge
frames the adapter would normally use for snapshot/scene activation —
the command leaves the wire, the device just ignores it. For those
SKUs the adapter routes the operation through the Cloud REST API
instead, which takes 2–5 s but actually works.

This is configured per-SKU in `devices.json` (the `transportOverrides`
field, since v2.10.0). If you have a device that should be on the
list but isn't — open an issue, the fix is a one-line catalog entry.

---

*38 entries · last update 2026-05-14*
