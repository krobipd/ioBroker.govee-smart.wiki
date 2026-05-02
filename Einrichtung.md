[English](Setup) | **Deutsch**

# Einrichtung

## Was dieser Adapter kann

Steuert alle **Govee WiFi-Geräte**:

- Lights — Strips, Glühbirnen, Panels, Curtain Lights, …
- Sensoren — Govee Thermometer und Hygrometer (z.B. H5179)
- Appliances — Heizgeräte, Luftbefeuchter, Wasserkocher, Eiswürfelbereiter, Lüfter, Luftreiniger, …

Die Wiki-Seite **[Geräte](Geraete)** listet jedes vom Adapter bekannte Modell und seinen Test-Status (verifiziert ✅, User-bestätigt 🟢, experimentell ⚪).

## Was nicht

- **Govee-Geräte ohne WiFi** — Bluetooth-only-Geräte sprechen kein WiFi. Der Adapter hat keinen BLE-Stack, und ein BLE-Stack ist nicht geplant.
- Govee-Funktionen, die es über WiFi nicht gibt (z.B. Knopf-Shortcuts auf einer Govee-Fernbedienung)

## Kanäle

Der Adapter nutzt jeden verfügbaren Govee-Kanal und wählt pro Gerät den schnellsten.

| Kanal | Wofür | Voraussetzung |
|---|---|---|
| **LAN** (UDP) | Lights mit aktivierter LAN-Funktion | nichts |
| **AWS IoT MQTT** | Echtzeit-Status-Push für Lights | Govee E-Mail + Passwort |
| **OpenAPI MQTT** | Push-Events für Sensoren und Appliances (lackWater, iceFull, bodyAppeared, …) | API-Key |
| **Cloud REST v2** | Capabilities, Szenen, Steuer-Fallback für alle Geräte | API-Key |
| **App API** | Sensor-Werte (Temperatur/Luftfeuchtigkeit) — Govees offizielle API liefert für Thermometer leer, die App-API nicht | Govee E-Mail + Passwort |

Sensoren und Appliances brauchen immer mindestens den API-Key — sie haben kein LAN-Protokoll.

## Credential-Stufen

| Du gibst ein | Du bekommst |
|---|---|
| nichts | Discovery, Power, Helligkeit, Farbe, Farbtemperatur, lokale Snapshots — für Lights mit LAN-Funktion |
| + API-Key | + Gerätenamen, Szenen, Segmente, Cloud-Snapshots, einfache Gruppen, **Sensor- und Appliance-Support** |
| + E-Mail und Passwort | + Echtzeit-Status-Push für Lights, volle Gruppensteuerung, **App-API-Sensor-Werte** |

## Govee API-Key bekommen

1. Govee Home App auf dem Handy öffnen
2. Profil → Einstellungen → Über uns → **Apply for API Key**
3. Grund eingeben, abschicken — der Key kommt per E-Mail innerhalb weniger Minuten

Der Key ist kostenlos, läuft nicht ab und gehört zu deinem Govee-Konto. Wie ein Passwort behandeln.

## E-Mail und Passwort

Der Adapter nutzt das gleiche Login wie die Govee Home App. Wenn du dich mit Google oder Apple angemeldet hast, setze in der App zuerst ein Passwort (Profil → Einstellungen → Konto → Passwort).

### Govee fordert einen Verifizierungscode an

Beim ersten Login eines neuen Clients (dieser Adapter, eine bestimmte Installation) schickt Govee einen 6-stelligen Code per E-Mail und wartet darauf bevor MQTT-Zugangsdaten ausgegeben werden. Das hat **nichts** mit Account-level 2FA zu tun — dein Konto braucht keine 2FA. Es ist eine einmalige Prüfung pro Client; sobald Govee diesen Adapter einmal gesehen hat, fragt es nicht mehr.

Wenn die Warnung im Log auftaucht (`Govee asked for one-time client verification`):

1. **Test-Login** in den Adapter-Einstellungen drücken — der Adapter ruft Govee, Govee schickt dir den Code per Mail.
2. Den Code in das Feld **Verifizierungs-Code** einfügen, speichern.
3. Beim nächsten Reconnect verwendet der Adapter den Code, Govee akzeptiert den Client, das Feld wird automatisch geleert.

Die MQTT-Credentials werden danach (verschlüsselt) über Restarts hinweg gespeichert — die Prozedur ist also einmalig pro Client.

## Netzwerk-Interface

Bei mehreren Netzwerk-Interfaces (WLAN *und* LAN, oder mehrere VLANs) lauscht der Adapter eventuell auf dem falschen und findet keine Geräte. In den Adapter-Einstellungen unter **Network Interface** das richtige wählen.

## Experimentelle Geräte-Unterstützung

Viele Govee-SKUs sind in `devices.json` eingetragen, aber kein Tester hat sie bisher bestätigt — sie zeigen ⚪ auf der [Geräte](Geraete)-Seite. Mit der Checkbox **"Experimentelle Geräte-Unterstützung aktivieren"** in den Adapter-Einstellungen werden für diese Geräte die SKU-spezifischen Quirk-Korrekturen scharf geschaltet (z.B. Farbtemperatur-Bereiche). Die Geräte selbst tauchen unabhängig vom Schalter im State-Tree auf — der Schalter steuert nur, ob bekannte Korrekturen greifen.
