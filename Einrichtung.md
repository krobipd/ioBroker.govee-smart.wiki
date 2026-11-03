[English](Setup) | **Deutsch**

# Einrichtung

## Was dieser Adapter kann

Steuert alle **Govee WiFi-Geräte**:

- Lights — Strips, Glühbirnen, Panels, Curtain Lights, …
- Sensoren — Govee Thermometer und Hygrometer (z.B. H5179)
- Appliances — Heizgeräte, Luftbefeuchter, Wasserkocher, Eiswürfelbereiter, Lüfter, Luftreiniger, …

Die Wiki-Seite **[Geräte](Geraete)** listet jedes vom Adapter bekannte Modell und seinen Test-Status (verifiziert ✅, User-bestätigt 🟢, ungetestet ⚪).

## Was nicht

- **Govee-Geräte ohne WiFi** — Bluetooth-only-Geräte sprechen kein WiFi. Der Adapter hat keinen BLE-Stack, und ein BLE-Stack ist nicht geplant.
- Govee-Funktionen, die es über WiFi nicht gibt (z.B. Knopf-Shortcuts auf einer Govee-Fernbedienung)

## Kanäle

Der Adapter nutzt jeden verfügbaren Govee-Kanal und wählt pro Gerät den schnellsten.

| Kanal | Wofür | Voraussetzung |
|---|---|---|
| **LAN** (UDP) | Lights mit aktivierter LAN-Funktion | nichts |
| **AWS IoT MQTT** | Echtzeit-Status-Push für Lights | Govee E-Mail + Passwort |
| **OpenAPI MQTT** | Push-Events für Sensoren und Appliances (lack_water, ice_full, body_appeared, …) | API-Key |
| **Cloud REST v2** | Capabilities, Szenen, Steuer-Fallback für alle Geräte | API-Key |
| **App API** | Sensor-Werte (Temperatur/Luftfeuchtigkeit) — Govees offizielle API liefert für Thermometer leer, die App-API nicht | Govee E-Mail + Passwort |

Sensoren und Appliances brauchen immer mindestens den API-Key — sie haben kein LAN-Protokoll.

## Credential-Stufen

| Du gibst ein | Du bekommst |
|---|---|
| nichts | Discovery, Power, Helligkeit, Farbe, Farbtemperatur, lokale Snapshots — für Lights mit LAN-Funktion |
| + API-Key | + Gerätenamen, Szenen, Segmente, Cloud-Snapshots, **Sensor- und Appliance-Support** |
| + E-Mail und Passwort | + Echtzeit-Status-Push für Lights, **App-Gruppen** (sie brauchen beides — siehe [Gruppen](Gruppen)), **App-API-Sensor-Werte** |

## Govee API-Key bekommen

1. Govee Home App auf dem Handy öffnen
2. Profil → Einstellungen → Über uns → **Apply for API Key**
3. Grund eingeben, abschicken — der Key kommt per E-Mail innerhalb weniger Minuten

Der Key ist kostenlos, läuft nicht ab und gehört zu deinem Govee-Konto. Wie ein Passwort behandeln.

## E-Mail und Passwort

Der Adapter nutzt das gleiche Login wie die Govee Home App. Wenn du dich mit Google oder Apple angemeldet hast, setze in der App zuerst ein Passwort (Profil → Einstellungen → Konto → Passwort).

Wichtig: Die Anmeldung über **„Mit Apple anmelden“** oder **„Über Google anmelden“** zählt dabei nicht — sie funktioniert nur innerhalb der App, der Adapter kann ausschließlich die Kombination aus E-Mail-Adresse und Passwort verwenden. Ob deine Zugangsdaten stimmen, testest du so: in der Govee Home App abmelden und bewusst über die Felder **E-Mail-Adresse** und **Passwort** wieder anmelden — nicht über einen der Apple-/Google-Anmelde-Buttons.

Meldet der Adapter `Login failed: email not registered`, obwohl die App funktioniert, meldet sich die App über Apple oder Google an — oder die E-Mail-Adresse des Kontos wurde irgendwann geändert. In beiden Fällen: für die aktuelle Konto-E-Mail ein Passwort setzen (siehe oben), in der App mit genau dieser Kombination anmelden und prüfen, dass deine Geräte dort auftauchen — dann dieselbe Kombination im Adapter eintragen. App und Adapter müssen mit demselben Konto laufen. Erst wenn das sichergestellt ist und ein Gerät in genau diesem Konto trotzdem fehlt, bleibt als allerletzter Schritt, es neu anzulernen.

### Wo das alles eingetragen wird: die Verbindungs-Karte

Seit v2.25.0 zeigen die Adapter-Einstellungen EINE Karte **Govee-Verbindung** statt einer Reihe einzelner Felder und Schalter. Sie hat drei Zeilen, jede mit einem Status-Punkt (grün = verbunden, grau = nicht eingerichtet):

| Zeile | Wofür |
|---|---|
| **LAN** | Läuft immer, nichts einzutragen. Lokale Steuerung für Lampen. |
| **Cloud-API-Key** | Optional. Bringt Gerätenamen, Szenen, Snapshots und Segmente. |
| **Echtzeit-Status** | Optional. E-Mail + Passwort deines Govee-Kontos, dann **Verbinden**. Schaltet den Live-Statuspush frei. |

**Verbinden** meldet sich sofort mit dem an, was du gerade eingetippt hast — du musst vorher nicht speichern. Meldet die Karte Erfolg, speicherst du die Einstellungen, damit der Login erhalten bleibt.

> Die Karte braucht **Admin 8**. Der Adapter fordert `admin >= 8.2.0`; auf einem älteren Admin kann die Einstellungsseite sie nicht darstellen.

### Govee fordert einen Verifizierungscode an

Beim ersten Login eines neuen Clients (dieser Adapter, eine bestimmte Installation) schickt Govee einen 6-stelligen Code per E-Mail und wartet darauf bevor MQTT-Zugangsdaten ausgegeben werden. Das hat **nichts** mit Account-level 2FA zu tun — dein Konto braucht keine 2FA. Es ist eine einmalige Prüfung pro Client; sobald Govee diesen Adapter einmal gesehen hat, fragt es nicht mehr.

Du musst dafür nichts anstoßen: sobald Govee fragt, klappt die Karte unter der Echtzeit-Zeile einen Code-Bereich auf, mit dem Hinweis, dass ein Code an deine Mailadresse ging.

1. Den 6-stelligen Code aus der Mail in das Feld **Bestätigungscode** eintippen.
2. **Code bestätigen** drücken. Kam der Code zu spät oder hast du dich vertippt, holt **Neuen Code anfordern** einen frischen.
3. Sobald Govee ihn akzeptiert, meldet die Karte das. Einstellungen speichern — der Status-Punkt wird grün, sobald der Adapter selbst damit wieder verbunden ist.

Braucht der Hintergrund-Login später erneut einen Code, während die Einstellungen zu sind, bekommst du eine Benachrichtigung (Glocken-Symbol in der Admin-Kopfzeile), die dich zurück auf die Karte schickt. Der ganze Ablauf zum Anfordern und Eintragen lebt nur in dieser Karte — es gibt keinen zweiten Schalter woanders.

Die MQTT-Credentials werden danach (verschlüsselt) über Restarts hinweg gespeichert — die Prozedur ist also einmalig pro Client.

## Wie Credentials gespeichert werden

Seit v2.11.0 verschlüsselt der Adapter **API-Key, Govee-Passwort und den 6-stelligen Verifizierungscode** bei der Speicherung. Der js-controller übernimmt das transparent — du gibst die Werte wie gewohnt in den Adapter-Einstellungen ein, die On-Disk-Darstellung ist verschlüsselt.

**Einmaliger Upgrade-Hinweis:** Wer von einer älteren Version kommt, in der diese Felder noch Klartext waren, sieht nach dem Update auf v2.11.0 in den Adapter-Einstellungen eventuell Müll-Zeichen — API-Key und Govee-Passwort einmal neu eingeben, speichern, fertig. Frische Installationen sind nicht betroffen.

Das verschlüsselte MQTT-Bundle (aus dem ersten erfolgreichen Login abgeleitet) war schon immer von der Verschlüsselung erfasst — da ist nichts zu tun.

## Netzwerk-Interface

Bei mehreren Netzwerk-Interfaces (WLAN *und* LAN, oder mehrere VLANs) lauscht der Adapter eventuell auf dem falschen und findet keine Geräte. In den Adapter-Einstellungen unter **Network Interface** das richtige wählen.

## Lampen in einem anderen Subnetz

Die Suche fragt auf drei Wegen gleichzeitig: die Govee-Multicast-Adresse, die Broadcast-Adresse des Netzes der gewählten Netzwerkkarte (bei „alle Interfaces“ das Netz jeder Karte) und jede Lampe, die der Adapter schon kennt. Gesucht wird nur dort, wo ioBroker selbst eine Netzwerkkarte hat. Liegen die Lampen in einem gerouteten Netz (zum Beispiel einem eigenen IoT-VLAN), gibt es zwei Wege: ioBroker bekommt in diesem Netz eine eigene Schnittstelle, oder der Router leitet Multicast und Broadcast auf den Ports 4001/4002 weiter (Multicast-Relay). Die Einstellung „Zusätzliche Suchadressen“ aus 2.40.0 gibt es seit 2.41.0 nicht mehr.

## Ports

| Port | Protokoll | Richtung | Zweck |
|---|---|---|---|
| 4001 | UDP | Ausgehend (Multicast 239.255.255.250) | LAN-Geräte-Discovery |
| 4002 | UDP | Eingehend | LAN-Geräte-Antworten |
| 4003 | UDP | Ausgehend | LAN-Geräte-Befehle |

Alle Ports sind vom Govee-LAN-Protokoll vorgegeben und können nicht geändert werden. Wenn dein ioBroker-Server hinter einer Firewall oder in einem separaten VLAN steht, muss UDP-Traffic auf diesen Ports deine Govee-Geräte erreichen können.

Seit 2.37.0 zeigen die Einstellungen den eingehenden Port 4002 als schreibgeschütztes Feld: die Portprüfung der Admin warnt, wenn ein anderer Adapter auf demselben Host ihn schon belegt, und eine zweite Instanz dieses Adapters kann ihn nicht teilen.

**Port 4002 von einem anderen Programm belegt.** Seit 2.40.0 teilt der Adapter den Port 4002 nicht mehr mit einem anderen Programm (zweite Instanz, homebridge-govee, govee2mqtt auf demselben Host). Vorher bekamen beide den Port und nur eines die Antworten der Lampen — still. Jetzt stoppt der lokale Kanal mit einer Warnung und einem Hinweis in der Admin, das andere Programm zu beenden; danach diese Instanz neu starten.

## Ungetestete Geräte

Viele Govee-SKUs sind in `devices.json` eingetragen, aber kein Tester hat sie bisher bestätigt — sie zeigen ⚪ auf der [Geräte](Geraete)-Seite. Sie erscheinen und laufen wie jedes andere Gerät, und jede Korrektur, die der Katalog für ein Modell mitbringt (z.B. einen Farbtemperatur-Bereich), gilt für genau dieses Modell. Beim Start nennt das Log so ein Modell „untested“ und bittet um einen Diagnosebericht: im Reiter **Experte** unter **Diagnose** den Bericht erzeugen und die Datei an ein GitHub-Issue anhängen — damit steigt das Modell auf.
