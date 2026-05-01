[English](State-Tree) | **Deutsch**

# Datenpunkte

Übersicht, welche Datenpunkte wo landen. Der Adapter legt nur die Kanäle und States an, die das jeweilige Gerät tatsächlich unterstützt — ein Thermometer bekommt keinen `control`-Kanal, eine Lampe kein `sensor`. Der Baum unten ist also der **Maximalfall**; deine Instanz ist eine Teilmenge.

## Adapter-Root

```
govee-smart.0.
├── info.connection                  (Adapter-Gesamtstatus)
├── info.mqttConnected               (AWS IoT MQTT — Statuspush für Lights)
├── info.cloudConnected              (Cloud REST API — Capabilities, Szenen, Fallback)
├── info.openapiMqttConnected        (OpenAPI MQTT — Events für Sensoren/Appliances)
├── info.refresh_cloud_data          (`true` schreiben, um Geräteliste + Szenen-Bibliotheken neu zu laden)
├── devices.<sku_shortid>.…          (ein Ordner pro Gerät, siehe unten)
└── groups.…                         (Gruppen aus der Govee Home App, nur mit MQTT-Credentials)
```

`<sku_shortid>` ist der Govee-Produktcode plus die letzten vier Hex-Zeichen der Geräte-ID, z.B. `h61be_1d6f`. Ordner-IDs sind stabil; Umbenennungen in der Govee-App ändern nur `info.name`.

## Lights

```
devices.h61be_1d6f.
├── info.name / .model / .serial / .ip
├── info.online / .type
├── info.diagnostics_export          (Button — `true` schreiben für Diagnostik-Dump)
├── info.diagnostics_result          (JSON-Output des Exports)
├── info.diagnostics_tier             (verified / reported / seed / unknown — siehe Geräte-Seite)
├── control.power / .brightness / .colorRgb / .colorTemperature
├── control.gradient_toggle          (nur wenn das Gerät es kann)
├── scenes.light_scene               (Govee-Preset-Szenen — Dropdown)
├── scenes.diy_scene                 (DIY-Szenen aus der Govee Home App)
├── scenes.scene_speed               (nur wenn mindestens eine Szene Speed unterstützt)
├── music.music_mode                 (Energic / Spectrum / Rolling / Rhythm)
├── music.music_sensitivity / .music_auto_color
├── snapshots.snapshot_cloud         (Govee-App-Snapshots)
├── snapshots.snapshot_local         (vom Adapter gespeicherte Snapshots)
├── snapshots.snapshot_save / .snapshot_delete   (Name schreiben zum Speichern/Löschen lokaler Snapshots)
└── segments.count / .command        (Per-Segment Farbe und Helligkeit, siehe Segmente-Seite)
    └── segments.0 / .1 / …          (ein Kanal pro Segment, mit .color und .brightness)
```

## Sensoren und Appliances

```
devices.h5179_3c1b.
├── info.name / .model / .serial / .online
├── info.diagnostics_export / .diagnostics_result / .diagnostics_tier
├── control.power / .targetTemperature / .workMode / …    (nur was das Gerät freigibt)
├── sensor.temperature / .humidity / .battery             (nur wenn das Gerät sie meldet)
└── events.lackWater / .iceFull / .bodyAppeared / …       (nur wenn das Gerät solche sendet)
```

Sensoren und Appliances haben kein LAN-Protokoll — Werte kommen alle 2 Minuten aus der App-API, Events sofort über den OpenAPI-MQTT-Broker (wenn verbunden).

## Gruppen

```
groups.
├── info.online                      (true wenn die Cloud-Verbindung steht)
└── basegroup_1311.
    ├── info.name / .members / .membersUnreachable
    ├── control.power / .brightness / .colorRgb / .colorTemperature   (Fan-Out auf Mitglieder)
    ├── scenes.light_scene           (Schnittmenge aller Mitglieder)
    └── music.music_mode             (Schnittmenge aller Mitglieder)
```

`basegroup_<id>` ist eine Gruppe aus der Govee Home App. Der Adapter bildet die Capability-Schnittmenge der Mitglieder und legt nur States an, die alle Mitglieder beherrschen — keine halb-funktionierenden Befehle.

## Konventionen

- **Hot Path** (`power`, `brightness`, `colorRgb`, `colorTemperature`) geht über LAN, sobald LAN erreichbar ist.
- **Cloud-only** Datenpunkte fallen auf Cloud REST zurück, wenn LAN die Capability nicht beherrscht (Szenen werden lokal aktiviert wo möglich, siehe [Szenen und Snapshots](Szenen-und-Snapshots)).
- **Sensor- und Event**-Datenpunkte sind read-only — Schreiben wird ignoriert.
- **Leere Kanäle** werden automatisch entfernt. Wenn du `scenes/` nicht siehst, exponiert dein Gerät keine Szenen-Capabilities zur Cloud.

## Tier-Labels (info.diagnostics_tier)

| Tier         | Bedeutung                                                                |
|--------------|--------------------------------------------------------------------------|
| **verified** | Auf echter Hardware bestätigt — volle SKU-spezifische Korrekturen aktiv. |
| **reported** | Community-Report, wird wie verified behandelt.                           |
| **seed**     | Beta. SKU-Korrekturen greifen nur, wenn **Experimentelle Geräte-Unterstützung aktivieren** in den Adapter-Einstellungen aktiv ist. |
| **unknown**  | SKU steht noch nicht im Katalog. `info.diagnostics_export` drücken und JSON in ein GitHub-Issue posten.    |
