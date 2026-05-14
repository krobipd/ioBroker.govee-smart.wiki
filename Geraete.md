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

### Lights (21)

| SKU | Govee-Name | Status | Seit | Hinweis |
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
| `H61A8` | Outdoor Neon LED Strip 10m | ✅ | v2.5.2 | Snapshots laufen über Cloud (v2.10.0) |
| `H61BA` | Glide Wall Light | ✅ | v1.0.0 | |
| `H61BC` | Glide Hexa Light Panels | ✅ | v1.0.0 | |
| `H61BE` | Glide Wall Light Wide | ✅ | v1.0.0 | |
| `H61D5` | LED Strip | ✅ | v2.1.2 | |
| `H70B3` | Curtain Lights | ✅ | v1.0.0 | Pixel-Matrix — Snapshots + Szenen über Cloud (v2.10.0) |
| `H70C5` | Christmas String Lights | ✅ | v1.0.0 | Pixel-Matrix — Snapshots + Szenen über Cloud (v2.10.0) |
| `H70D1` | Icicle Lights | ✅ | v1.0.0 | |

### Thermometer / Hygrometer (4)

| SKU | Govee-Name | Status | Seit |
| --- | --- | --- | --- |
| `H5051` | Thermo-Hygrometer | ⚪ | v2.0.0 |
| `H5100` | Thermo-Hygrometer | ⚪ | v2.0.0 |
| `H5103` | Thermo-Hygrometer | ⚪ | v2.0.0 |
| `H5179` | Wifi Thermometer | ✅ | v2.0.0 |

### Heizgeräte (9)

| SKU | Govee-Name | Status | Seit |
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

### Wasserkocher (3)

| SKU | Govee-Name | Status | Seit |
| --- | --- | --- | --- |
| `H7170` | Smart Kettle | ⚪ | v2.0.0 |
| `H7171` | Smart Kettle (M1-M4) | ⚪ | v2.0.0 |
| `H7173` | Smart Kettle (Tea/Coffee/DIY) | ⚪ | v2.0.0 |

### Eiswürfelbereiter (1)

| SKU | Govee-Name | Status | Seit |
| --- | --- | --- | --- |
| `H7172` | Smart Ice Maker | ⚪ | v2.0.0 |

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

1. `diag.export` deines Geräts auf `true` setzen
2. Inhalt von `diag.result` kopieren (JSON-Datei)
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

## Warum „Snapshots über Cloud" bei manchen SKUs

Einige Govee-Modelle haben Firmware, die die nötigen LAN-Bridge-Frames für
Snapshot- und Szenen-Aktivierung stumm verwirft — der Befehl verlässt den
Adapter, das Gerät ignoriert ihn einfach. Für diese SKUs routet der Adapter
die Operation über die Cloud-REST-API, die zwar 2–5 s braucht, aber
funktioniert.

Eingestellt wird das per SKU in `devices.json` (Feld `transportOverrides`,
seit v2.10.0). Wenn dein Gerät auf der Liste fehlen sollte — Issue
aufmachen, der Fix ist ein einzeiliger Katalog-Eintrag.

---

*38 Einträge · Stand 2026-05-14*
