[English](Sensors-and-Appliances) | **Deutsch**

# Sensoren und Appliances

Diese Seite behandelt alles **außer Lampen** — Govee-Thermometer, Heizgeräte, Wasserkocher, Eiswürfelbereiter, Lüfter, Luftbefeuchter und der Rest. Für Lights siehe [Segmente](Segmente), [Szenen und Snapshots](Szenen-und-Snapshots) und [Gruppen](Gruppen).

## Was du brauchst

| Du gibst ein | Sensor- / Appliance-Support |
|---|---|
| nichts | nichts — diese Geräte haben kein LAN-Protokoll |
| API-Key | voller Lese-Zugriff (Capabilities, State, Steuer-Befehle), Push-Events via OpenAPI MQTT |
| E-Mail + Passwort | + Thermometer-Werte via App-API (Govees offizielle API liefert für Thermometer-SKUs leer) |

## State-Tree

Ein typischer Sensor oder eine Appliance landet unter `devices.<sku>_<id>` mit diesen Channels:

```
devices.h5179_aabb.
├── info.name / .model / .serial / .online
├── control.power / .targetTemperature / .workMode / …  (nur was das Gerät wirklich bietet)
├── sensor.temperature / .humidity / .battery / .co2   (nur wenn das Gerät sie meldet)
├── events.lack_water / .ice_full / .body_appeared / …  (nur wenn das Gerät Events sendet)
└── diag.export / .result / .tier   (Self-Service-Diagnostik — diag.result in ein GitHub-Issue posten)
```

Channels die für ein Gerät nicht gelten, werden nicht angelegt — kein leerer `events/`-Channel bei einem Thermometer. Den vollständigen Layout-Überblick für alle Gerätetypen findest du auf der [Datenpunkte](Datenpunkte)-Seite.

`info.online` spiegelt, was App-API und OpenAPI-MQTT zum Gerät melden. Seit v2.1.0 trackt der State beide Kanäle — Werte werden nur weiterhin aktualisiert solange `info.online = true`. Solange der Adapter selbst gestoppt ist, gilt jedes Gerät unabhängig davon als offline — siehe [Verhalten](Verhalten#was-beim-stoppen-des-adapters-passiert).

## Wie Updates ankommen

| Kanal | Takt | Beispiel |
|---|---|---|
| **App-API-Poll** | alle 2 Minuten | H5179 Thermometer Temperatur/Luftfeuchtigkeit/Batterie |
| **OpenAPI-MQTT-Push** | sofort wenn verbunden | "kein Wasser im Tank"-Event vom Luftbefeuchter |
| **Cloud-REST-Poll** | bei Bedarf (Fallback beim Schreiben) | Ziel-Temperatur an ein Heizgerät senden |

Der 2-Minuten-Takt der App-API ist fix. Wer schnellere Sensor-Updates will: OpenAPI-MQTT liefert Events — aber Govee pusht nur bei *Änderung*, nicht periodisch.

## Verbindungs-Status

Zwei Info-States zeigen was gerade läuft:

- `info.openapiMqttConnected` — boolean, true wenn der OpenAPI-MQTT-Broker verbunden ist. Voraussetzung für Push-Events. Unabhängig vom AWS IoT MQTT für Lights.
- `info.connection` — generelle Adapter-Gesundheit.

## Mein Gerät erscheint, aber die Werte sehen falsch aus

1. Am Gerät `diag.export` auf `true` setzen. Das Ergebnis landet in `diag.result` als JSON.
2. [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues) öffnen, JSON einfügen, Symptom beschreiben.
3. Falls ein Quirk-Fix in `devices.json` landet, schaltet das nächste Adapter-Release ihn für alle scharf.

Bei SKUs die auf der [Geräte](Geraete)-Seite ⚪ zeigen, zusätzlich die Checkbox **"Experimentelle Geräte-Unterstützung aktivieren"** in den Adapter-Einstellungen anhaken — damit greifen die SKU-spezifischen Korrekturen für ungeprüfte Modelle.

## Mein Gerät wird gar nicht unterstützt

GitHub-Issue mit dem Diagnostics-JSON öffnen. Der Adapter ist capability-driven, die meisten Govee-WiFi-Geräte funktionieren out-of-the-box bevor sie in `devices.json` stehen. Die Geräte-Seite dokumentiert nur wer was bestätigt hat.
