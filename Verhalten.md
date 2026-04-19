[English](Behavior) | **Deutsch**

# Verhalten

## Ordnernamen

Geräteordner heißen **`sku_shortid`** — also z.B. `h61be_1d6f`. Der Name aus der Govee Home App steht in `common.name` und in `info.name`, aber die Ordner-ID bleibt stabil.

**Warum:** Namen in der Govee Home App kann man jederzeit ändern. Würde sich die Ordner-ID mitändern, würden alle Skripte und Visualisierungen beim Umbenennen brechen. `sku_shortid` ist felsenfest.

**Navigation:** In ioBroker Objekte steht der Klartext-Name neben dem Ordner — du musst dir die ID nicht merken.

## Startdauer

Der erste Start nach frischer Installation dauert bis zu einer Minute. Der Adapter:

1. Scannt das LAN nach Geräten
2. Meldet sich am MQTT an (wenn E-Mail+Passwort eingetragen)
3. Holt die Geräteliste und Szenen-Bibliotheken aus der Cloud (wenn API-Key eingetragen)

Danach sind Neustarts schnell — alles wird lokal gecached. Volle Cloud-Last erst wieder nach 14 Tagen ohne Gerät-Sichtung (Cache-Pflege) oder nach einem Versions-Update.

## Warum manche Aktionen schnell sind, andere langsam

- **LAN-Befehle** (Power, Helligkeit, Farbe, lokaler Snapshot-Restore, Segmente): unter 50 ms, quasi sofort
- **Szenen / Musik / Cloud-Snapshots per BLE-over-LAN**: immer noch schnell, ca. 100 ms
- **Cloud-REST als Fallback** (nur wenn LAN ausfällt): mehrere hundert ms, kann rate-limitiert sein

Der Adapter nimmt immer den schnellsten verfügbaren Kanal. Dauert ein Befehl mal länger, ist meist LAN nicht erreichbar und Cloud ist eingesprungen.

## Status-Updates

- **Mit E-Mail und Passwort:** Echtzeit-Push per MQTT, ioBroker zeigt Änderungen sofort
- **Ohne MQTT:** du siehst nur Werte die der Adapter *selbst schreibt* — wenn du etwas über die Govee-App oder eine Fernbedienung änderst, merkt das ioBroker erst beim nächsten LAN-Poll

## Wenn etwas nicht stimmt

### Irgendwas läuft schief

Jedes Gerät hat einen **`info.diagnostics_export`**-Button. Drücken schreibt ein strukturiertes JSON in `info.diagnostics_result` mit allem was man zur Diagnose braucht: Capabilities, Szenen, State, angewendete Quirks.

Ein [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues) aufmachen, JSON einfügen, Problem beschreiben. Das löst es meistens.

### Schnellcheck bei typischen Symptomen

| Symptom | Als Erstes prüfen |
|---|---|
| Keine Geräte gefunden | LAN in der Govee Home App aktiviert, richtiges Netzwerk-Interface in den Adapter-Einstellungen |
| Szenen-Dropdown leer | API-Key eingetragen, Adapter einmal neugestartet nach dem Eintragen |
| Segment-Farben ändern sich nicht | API-Key vorhanden, `info.online = true`, Gerät unterstützt Segmente |
| Gruppe schaltet nur Strom um | E-Mail und Passwort eingetragen (für volle Gruppensteuerung nötig) |
| Status aktualisiert sich nicht | E-Mail und Passwort für MQTT eingetragen, oder akzeptieren dass ohne MQTT nur Adapter-initiierte Änderungen sichtbar sind |

### Falsche Farbtemperatur-Bereiche oder kaputte Metadaten

Manche Gerätemodelle liefern falsche Metadaten über die Cloud. Der Adapter hat eingebaute Korrekturen für bekannte Fälle. Findest du einen neuen, kannst du einen **Community-Quirk** ergänzen (eine JSON-Datei in `/opt/iobroker/iobroker-data/govee-smart.0/community-quirks.json`). Das Format steht im [README](https://github.com/krobipd/ioBroker.govee-smart#community-quirks). Meistens besser: über GitHub Issue melden (mit Diagnostics-Export) — eingebaute Quirks helfen allen.
