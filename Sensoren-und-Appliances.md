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
└── diag.export / .lastExport / .tier  (Self-Service-Diagnostik — Bericht als Datei anhängen)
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

1. Im Adapter den Reiter **Diagnose** öffnen, Gerät wählen und den Knopf drücken — der Browser legt eine Berichtsdatei ab. (Der Knopf `diag.export` am Gerät tut dasselbe; die Datei wartet dann in der Dateiablage der Instanz.)
2. [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues) öffnen, **die Datei anhängen**, Symptom beschreiben. Der Bericht ist anonymisiert — Adressen und Gerätenamen sind durch Marken ersetzt, Zugangsdaten entfernt.
3. Falls ein Quirk-Fix in `devices.json` landet, schaltet das nächste Adapter-Release ihn für alle scharf.

Bei SKUs die auf der [Geräte](Geraete)-Seite ⚪ zeigen, zusätzlich die Checkbox **"Experimentelle Geräte-Unterstützung aktivieren"** in den Adapter-Einstellungen anhaken — damit greifen die SKU-spezifischen Korrekturen für ungeprüfte Modelle.

## Warum Appliance-Befehle begrenzt sind

Govee gibt einem Appliance **100 Cloud-Aufrufe pro Tag** — gegenüber 10.000 für das ganze Konto —
und Appliances haben keinen lokalen Weg, jede einzelne Schreiboperation ist also ein Cloud-Aufruf.
Der Adapter führt deshalb ein Tagesbudget je Appliance (90, mit Sicherheitsabstand). Von sich aus
verbraucht er es nie: es gibt keinen regelmäßigen Geräte-Abruf. Ein Skript schon — wer alle fünf
Minuten schreibt, liegt bei 288 am Tag. Ist das Budget eines Geräts aufgebraucht, sagt das Log es
einmal, und weitere Befehle werden bis zu Govees Tageswechsel übersprungen.

## Mein Gerät wird gar nicht unterstützt

GitHub-Issue öffnen und einen Diagnosebericht anhängen. Der Adapter ist capability-driven, die meisten Govee-WiFi-Geräte funktionieren out-of-the-box bevor sie in `devices.json` stehen. Die Geräte-Seite dokumentiert nur wer was bestätigt hat.
