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

### Lights (19)

| SKU | Govee name | Status | Since | Notes |
| --- | --- | --- | --- | --- |
| `H6003` | LED Bulb | ⚪ | — | Platform-API broken |
| `H6022` | LED Bulb (RGBWW) | ⚪ | — | Color-Temp 2700–6500K. API claims 2000-9000K, real range narrower |
| `H6053` | LED Glide | ⚪ | — | Platform-API broken, No LAN |
| `H60A1` | LED Bulb | ⚪ | — | Color-Temp 2200–6500K. API claims 2000-9000K, real range narrower |
| `H6102` | LED Strip | ⚪ | — | Platform-API broken, No LAN |
| `H6119` | LED Strip | ⚪ | — | Platform-API broken, No LAN |
| `H612F` | RGBIC LED Strip | ✅ | v1.0.0 | — |
| `H6141` | LED Strip | ⚪ | — | Platform-API broken |
| `H6159` | LED Strip | ⚪ | — | Platform-API broken |
| `H617C` | LED Strip | ⚪ | — | Platform-API broken, No LAN |
| `H617E` | LED Strip | ⚪ | — | Platform-API broken, No LAN |
| `H617F` | LED Strip | ⚪ | — | Platform-API broken, No LAN |
| `H618A` | RGBIC Strip Lights | ✅ | v1.0.0 | — |
| `H61BA` | Glide Wall Light | ✅ | v1.0.0 | — |
| `H61BC` | Glide Hexa Light Panels | ✅ | v1.0.0 | — |
| `H61BE` | Glide Wall Light Wide | ✅ | v1.0.0 | Cloud meldet weniger Segmente als real vorhanden — MQTT AA A5 lernt korrekten Wert über Cache (resolveSegmentCount, ab v1.7.0) |
| `H70B3` | Curtain Lights | ✅ | v1.0.0 | Keine Segmente — Scenes mit scenceParam laufen über Cloud-Fallback (ab v1.10.0) |
| `H70C5` | Christmas String Lights | ✅ | v1.0.0 | — |
| `H70D1` | Icicle Lights | ✅ | v1.0.0 | Cloud-API liefert widersprüchliche Segment-Counts pro Capability (segmentedBrightness=10, segmentedColorRgb=15) — resolveSegmentCount nimmt min (10, korrekt) |

### Thermometers / Hygrometers (4)

| SKU | Govee name | Status | Since | Notes |
| --- | --- | --- | --- | --- |
| `H5051` | Thermo-Hygrometer | ⚪ | — | App-API only. Quirk aus govee2mqtt — Platform-API liefert °F-Werte, App-API ist sauberer |
| `H5100` | Thermo-Hygrometer | ⚪ | — | App-API only. Quirk aus govee2mqtt — Platform-API liefert °F-Werte, App-API ist sauberer |
| `H5103` | Thermo-Hygrometer | ⚪ | — | App-API only. Quirk aus govee2mqtt — Platform-API liefert °F-Werte, App-API ist sauberer |
| `H5179` | Wifi Thermometer | ✅ | v2.0.0 | App-API only. OpenAPI v2 /device/state liefert leer; Werte kommen über App-API |

### Heaters (9)

| SKU | Govee name | Status | Since | Notes |
| --- | --- | --- | --- | --- |
| `H7130` | Smart Space Heater | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee |
| `H7131` | Smart Space Heater (mit Nachtlicht) | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee — Gerät hat zusätzlich RGB-Nachtlicht |
| `H7132` | Smart Space Heater | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee |
| `H7133` | Smart Space Heater (mit Nachtlicht) | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee — Gerät hat zusätzlich RGB-Nachtlicht |
| `H7134` | Smart Space Heater (mit Nachtlicht) | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee — Gerät hat zusätzlich Color-Temp-Nachtlicht |
| `H7135` | Smart Space Heater | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee |
| `H713A` | Smart Space Heater | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee |
| `H713B` | Smart Space Heater | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee |
| `H7160` | Smart Space Heater | ⚪ | — | Forum-Hinweis ohne Diagnostics — vermuteter brokenPlatformApi |

### Kettles (3)

| SKU | Govee name | Status | Since | Notes |
| --- | --- | --- | --- | --- |
| `H7170` | Smart Kettle | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee |
| `H7171` | Smart Kettle (M1-M4) | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee — Presets M1-M4 |
| `H7173` | Smart Kettle (Tea/Coffee/DIY) | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee — Presets Tea/Coffee/DIY |

### Ice makers (1)

| SKU | Govee name | Status | Since | Notes |
| --- | --- | --- | --- | --- |
| `H7172` | Smart Ice Maker | ⚪ | — | Quelle govee2mqtt — keine OpenAPI-MQTT-Events, Status nur per Cloud-Poll (Issue #343) |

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

1. Click `info.diagnostics_export` of your device in the object browser
2. Copy the contents of `info.diagnostics_result` (JSON)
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

---

*This page is auto-generated. 36 entries · 2026-04-25*
