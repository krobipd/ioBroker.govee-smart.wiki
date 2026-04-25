**Deutsch** | [English](Devices)

# Unterstützte Geräte

Diese Liste wird aus `devices.json` im Repo generiert. Jeder Eintrag steht für ein Govee-Modell (SKU). Ob ein Gerät bei dir funktioniert, hängt vom Status ab — siehe Status-Bedeutung weiter unten.

## Status-Bedeutung

### ✅ Voll getestet
Mehrere verifizierte Erfahrungsberichte liegen vor.

### 🟢 User-bestätigt
Erfahrungsbericht eines Anwenders liegt vor. Weitere Tests erwünscht.

### ⚪ Experimentell
Ungetestet, es liegen noch keine Erfahrungsberichte vor.
Standardmäßig deaktiviert — wenn du es ausprobieren willst, in der
Adapter-Konfiguration aktivieren. Dabei können Probleme auftreten oder
einzelne Funktionen fehlen.

## Geräte-Liste

### Lights (19)

| SKU | Govee-Name | Status | Seit | Hinweis |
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

### Thermometer / Hygrometer (4)

| SKU | Govee-Name | Status | Seit | Hinweis |
| --- | --- | --- | --- | --- |
| `H5051` | Thermo-Hygrometer | ⚪ | — | App-API only. Quirk aus govee2mqtt — Platform-API liefert °F-Werte, App-API ist sauberer |
| `H5100` | Thermo-Hygrometer | ⚪ | — | App-API only. Quirk aus govee2mqtt — Platform-API liefert °F-Werte, App-API ist sauberer |
| `H5103` | Thermo-Hygrometer | ⚪ | — | App-API only. Quirk aus govee2mqtt — Platform-API liefert °F-Werte, App-API ist sauberer |
| `H5179` | Wifi Thermometer | ✅ | v2.0.0 | App-API only. OpenAPI v2 /device/state liefert leer; Werte kommen über App-API |

### Heizgeräte (9)

| SKU | Govee-Name | Status | Seit | Hinweis |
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

### Wasserkocher (3)

| SKU | Govee-Name | Status | Seit | Hinweis |
| --- | --- | --- | --- | --- |
| `H7170` | Smart Kettle | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee |
| `H7171` | Smart Kettle (M1-M4) | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee — Presets M1-M4 |
| `H7173` | Smart Kettle (Tea/Coffee/DIY) | ⚪ | — | MQTT events. Quirk aus govee2mqtt + homebridge-govee — Presets Tea/Coffee/DIY |

### Eiswürfelbereiter (1)

| SKU | Govee-Name | Status | Seit | Hinweis |
| --- | --- | --- | --- | --- |
| `H7172` | Smart Ice Maker | ⚪ | — | Quelle govee2mqtt — keine OpenAPI-MQTT-Events, Status nur per Cloud-Poll (Issue #343) |

## Dein Gerät steht auf ⚪? So hilfst du uns

Wir haben dein Gerät noch nicht selbst getestet. Wenn du es ausprobierst,
hast du echte Daten — und unser Adapter wird mit jedem Bericht besser.

### Aktivieren

1. Adapter-Konfiguration öffnen (govee-smart in der ioBroker Instanzen-Liste)
2. Häkchen setzen: **„Experimentelle Geräte-Unterstützung aktivieren"**
3. Speichern → Adapter startet neu
4. Nach 1-2 Minuten: dein Gerät erscheint im Object-Browser unter
   `govee-smart.0.devices.<sku>_<id>`
5. Probier die Funktionen durch (Power, Helligkeit, Farbe, Modes — was
   dein Gerät eben kann)

### Daten exportieren und teilen

Egal ob es funktioniert oder nicht — bitte einen Bericht.

1. Im Object-Browser auf `info.diagnostics_export` deines Geräts klicken
2. Inhalt von `info.diagnostics_result` kopieren (JSON-Datei)
3. Auf GitHub ein Issue eröffnen:
   [Issue erstellen](https://github.com/krobipd/ioBroker.govee-smart/issues/new)
4. Beschreib kurz: was hast du probiert, was hat geklappt, was nicht.
   JSON anhängen oder reinkopieren.

Wenn du dich mit GitHub auskennst und gleich eine Code-Korrektur vorschlagen
willst: gerne ein Pull-Request gegen `devices.json`. Details in
[CONTRIBUTING.md](https://github.com/krobipd/ioBroker.govee-smart/blob/main/CONTRIBUTING.md).

### Was passiert mit deinem Bericht

Sobald wir Diagnostics von deinem Gerät haben, wandert es im nächsten Release
auf 🟢 **User-bestätigt** — dann ist es für alle ohne Sonder-Aktivierung
direkt nutzbar.

---

*Diese Seite ist automatisch generiert. 36 entries · 2026-04-25*
