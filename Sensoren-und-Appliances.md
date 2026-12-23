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

Ein typischer Sensor oder eine Appliance landet unter `devices.<sku>-<id>` mit diesen Channels:

```
devices.h5179-aabb.
├── info.name / .model / .serial / .online
├── info.tier                        (Katalog-Status des Modells — Bericht im Reiter Experte)
├── control.power / .target_temperature / .work_mode / .mode_value / …  (nur was das Gerät wirklich bietet)
├── sensor.temperature / .humidity / .battery / .co2   (nur wenn das Gerät sie meldet)
└── events.lack_water_event / .ice_full_event / .body_appeared_event / .dirt_detected_event  (nur wenn das Gerät Events sendet)
```

Channels die für ein Gerät nicht gelten, werden nicht angelegt — kein leerer `events/`-Channel bei einem Thermometer. Den vollständigen Layout-Überblick für alle Gerätetypen findest du auf der [Datenpunkte](Datenpunkte)-Seite.

**Ein Ereignis-Datenpunkt hält das zuletzt gemeldete Ereignis.** Govee schickt ein Ereignis, keine Entwarnung: wo die Fähigkeit einen Aufhebungswert deklariert (beim Anwesenheitssensor „abwesend“), setzt dieser den Datenpunkt zurück; wo sie keinen deklariert (beim Befeuchter „Wassermangel“), bleibt der Datenpunkt `true`, bis eine andere Quelle — der Status-Push des Geräts, die Zustandsabfrage, die Kontoliste — anderes meldet. Bis 2.39.x erreichte kein Ereignis überhaupt einen Datenpunkt.

**Heizgeräte mit Auto-Stopp-Einstellung** (der H7131 meldet sie) bekommen `control.auto_stop` neben `control.target_temperature`: was das Gerät bei der Zieltemperatur tut — aufhören zu heizen oder sie halten. Beide Datenpunkte senden denselben Befehl, eine Änderung des einen lässt den anderen stehen.

**Modus und Stufe gehören zusammen.** Der Modus eines Haushaltsgeräts steht in `control.work_mode`, die Stufe in `control.mode_value`. Es genügt, die Stufe zu setzen — den passenden Modus schickt der Adapter mit. Wie `mode_value` aussieht, hängt davon ab, was das Gerät meldet: eine Auswahlliste, wenn jede Stufe einen eigenen Namen hat, eine schlichte Zahl, wenn mehrere Modi dieselben Stufennummern belegen (Wasserkocher, manche Ventilatoren und Befeuchter), und gar kein Datenpunkt, wenn die Modi des Geräts keine Stufen haben. Ein Modus ohne eigene Stufen — bei den meisten Luftreinigern „Auto" — wird direkt über `control.work_mode` geschaltet.

Seit v2.35.0 folgen die Werte eines Haushaltsgeräts der eigenen Statusmeldung des Geräts: der
Luftreiniger H7127 schickt Modus, Stufe und Filterlebensdauer bei jeder Änderung — aus der App, aus
ioBroker oder am Gerät selbst — und der Adapter dekodiert diese Meldung, statt die Cloud zu fragen.
Die Cloud wird einmal beim Start gefragt, für die Werte, die das Gerät noch nicht gemeldet hat
(darunter die Luftqualität, bis ein Bericht sie sich ändern zeigt). Andere Haushaltsgeräte bekommen
das, sobald ein Diagnosebericht ihre Meldungen zeigt.

Dieselbe Meldung trägt den Ladestand der Akku-Tischlampe H1741 (seit v3.0.0), in `sensor.battery`.
Seit v3.3.0 zeigt der Datenpunkt die Balken der Govee-App als 0, 25, 50, 75 oder 100 Prozent; davor
stand dort die rohe Zahl, bei vollem Akku etwa 80. Sobald die Lampe in ihren Akku-Sparmodus wechselt, meldet sie nichts mehr, und der
letzte Stand bleibt bis zur nächsten Meldung stehen.

`info.online` spiegelt, was Govee zum Gerät meldet — die Kontoliste, die Zustandsabfrage beim Start, Cloud-Ereignisse und die eigene Statusmeldung des Geräts. Seit v2.1.0 trackt der State beide Kanäle — Werte werden nur weiterhin aktualisiert solange `info.online = true`. Solange der Adapter selbst gestoppt ist, gilt jedes Gerät unabhängig davon als offline — siehe [Verhalten](Verhalten#was-beim-stoppen-des-adapters-passiert).

## Wie Updates ankommen

| Kanal | Takt | Beispiel |
|---|---|---|
| **App-API-Poll** | alle 2 Minuten | H5179 Thermometer Temperatur/Luftfeuchtigkeit/Batterie |
| **OpenAPI-MQTT-Push** | sofort wenn verbunden | "kein Wasser im Tank"-Event vom Luftbefeuchter |
| **Cloud-REST-Poll** | bei Bedarf (Fallback beim Schreiben) | Ziel-Temperatur an ein Heizgerät senden |
| **Statusmeldung des Geräts** (Konto-Login) | sofort, bei jeder Änderung — je Modell dekodiert, H7127 seit v2.35.0, H1741 seit v3.0.0, Heizgeräte, Wasserkocher, H5106 und H5140 seit v3.3.0 | Modus, Stufe und Filterlebensdauer eines Luftreinigers; Ladestand einer Akkulampe; gemessene Temperatur |

Der 2-Minuten-Takt der App-API ist fix. Wer schnellere Sensor-Updates will: OpenAPI-MQTT liefert Events — aber Govee pusht nur bei *Änderung*, nicht periodisch.

## Geräte hinter einem Gateway

Batteriebetriebene Sensoren und Taster (zum Beispiel ein H5109-Poolthermometer oder ein H5126-Taster)
sprechen nicht selbst mit dem WLAN. Sie wachen auf, funken über eine kurze Funkstrecke zu einem
Govee-Gateway — oft ein kleiner Stecker, der dauerhaft am Strom hängt — und schlafen wieder ein. Das
Gateway reicht alles an die Cloud weiter.

Der Adapter zeigt unter `info.gateway`, an welchem Gateway ein Gerät hängt.

**Was das für die Erreichbarkeit bedeutet:** So ein Gerät kann nicht selbst belegen, dass es da ist —
deshalb **entscheidet sein Gateway, ob es überhaupt erreichbar sein kann**. Ist das Gateway nicht
erreichbar, ist es das Gerät auch nicht. Ein funktionierendes Gateway allein genügt aber nicht, um
das Gerät als erreichbar zu melden: eine leere Batterie oder ein Gerät außer Funkreichweite bleibt
stumm, während das Gateway munter weitermeldet. Was das Gerät selbst belegt, ist weiterhin ein
frischer eigener Messwert, gemessen an der Sende-Rate des Modells.

## Verbindungs-Status

Zwei Info-States zeigen was gerade läuft:

- `info.openapiMqttConnected` — boolean, true wenn der OpenAPI-MQTT-Broker verbunden ist. Voraussetzung für Push-Events. Unabhängig vom AWS IoT MQTT für Lights.
- `info.connection` — der Adapter arbeitet: true, solange mindestens ein Gerät antwortet.

## Mein Gerät erscheint, aber die Werte sehen falsch aus

1. Im Adapter den Reiter **Experte** öffnen, auf **Diagnose** drücken, Gerät wählen und den Knopf drücken — der Browser legt eine Berichtsdatei ab. Der Adapter behält keine Kopie.
2. [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues) öffnen, **die Datei anhängen**, Symptom beschreiben. Der Bericht ist anonymisiert — Adressen, Gerätenamen und WLAN-Namen sind durch Marken ersetzt, Zugangsdaten entfernt.
3. Falls ein Quirk-Fix in `devices.json` landet, schaltet das nächste Adapter-Release ihn für alle scharf.

**Temperaturen in °C oder °F.** Seit v3.3.0 steht jede Temperatur in der Einheit, die für das Gerät in der Govee-App eingestellt ist, und der Datenpunkt nennt diese Einheit. Ist die Einstellung nicht bekannt, ist es °C. Stellst du sie in der App um, ändern sich Wert und Einheit innerhalb von zwei Minuten mit; eine eigene Einstellung dafür hat der Adapter nicht. Die gemessene Temperatur (`sensor.temperature`) kommt nur mit einem Govee-Account: Govees API schickt eine Zahl, ohne zu sagen, ob es °C oder °F sind. Ohne Account gibt es diesen Datenpunkt nicht, Feuchte und CO₂ bleiben. Heizgeräte, Wasserkocher, der H5106 und der H5140 melden ihre Temperatur selbst, sie erscheint also mit der ersten Meldung. Eine Zieltemperatur wird in der Einheit gelesen, die Govee dazu nennt; nennt Govee keine, gibt es kein `control.target_temperature`.

## Warum Appliance-Befehle begrenzt sind

Govees erste API-Version gab einem Appliance **100 Cloud-Aufrufe pro Tag** — gegenüber 10.000 für das
ganze Konto; die aktuelle Dokumentation nennt gar kein Tageslimit, weder zurückgenommen noch bestätigt,
deshalb bleibt der Adapter bei den alten Zahlen, bis Govees Ratenlimit-Header zeigen, was gilt. Appliances
haben keinen lokalen Weg, jede einzelne Schreiboperation ist also ein Cloud-Aufruf.
Der Adapter führt deshalb ein Tagesbudget je Appliance (90, mit Sicherheitsabstand). Von sich aus
verbraucht er es nie: es gibt keinen regelmäßigen Geräte-Abruf. Ein Skript schon — wer alle fünf
Minuten schreibt, liegt bei 288 am Tag. Ist das Budget eines Geräts aufgebraucht, sagt das Log es
einmal, und weitere Befehle werden bis zu Govees Tageswechsel übersprungen.

## Mein Gerät wird gar nicht unterstützt

GitHub-Issue öffnen und einen Diagnosebericht anhängen. Der Adapter ist capability-driven, die meisten Govee-WiFi-Geräte funktionieren out-of-the-box bevor sie in `devices.json` stehen. Die Geräte-Seite dokumentiert nur wer was bestätigt hat.
