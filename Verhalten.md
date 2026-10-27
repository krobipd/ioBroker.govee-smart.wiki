[English](Behavior) | **Deutsch**

# Verhalten

## Ordnernamen

Geräteordner heißen **`sku-shortid`** — also z.B. `h61be-1d6f`. Zwei Geräte eines Modells, die auf dieselben vier Zeichen enden, bekommen je einen Ordner — das zweite trägt seine ganze Geräte-ID. Der Name aus der Govee Home App steht in `common.name` und in `info.name`, aber die Ordner-ID bleibt stabil.

**Warum:** Namen in der Govee Home App kann man jederzeit ändern. Würde sich die Ordner-ID mitändern, würden alle Skripte und Visualisierungen beim Umbenennen brechen. `sku-shortid` ist felsenfest.

**Navigation:** In ioBroker Objekte steht der Klartext-Name neben dem Ordner — du musst dir die ID nicht merken.

## Startdauer

Der erste Start nach frischer Installation dauert bis zu einer Minute. Der Adapter:

1. Scannt das LAN nach Geräten
2. Meldet sich am MQTT an (wenn E-Mail+Passwort eingetragen)
3. Holt die Geräteliste und Szenen-Bibliotheken aus der Cloud (wenn API-Key eingetragen)

Neustarts danach sind schnell, weil alles lokal gecached ist.

## Was im Startup-Log steht

Wenn der Adapter Discovery + Login + Cloud-Refresh durch hat, listet die Ready-Zeile die konfigurierten Kanäle mit Status:

```
LAN ✓  Cloud REST ✓  Lights Push ✓  Sensor Push ✓
```

Nicht konfigurierte Kanäle (kein API-Key, kein Account-Login) werden gar nicht erst aufgelistet — kein `Cloud REST ✗` bei jemandem, der bewusst nur LAN benutzt. Netzwerk- oder Cloud-Fehler erscheinen als lesbare Meldungen („timeout reaching Govee Cloud after 5 s", „rate-limited by Govee — will retry") statt roher Node.js-Fehler.

## Warum manche Aktionen schnell sind, andere langsam

- **LAN-Befehle** (Power, Helligkeit, Farbe, lokaler Snapshot-Restore, Segmente): praktisch sofort
- **Szenen, Musik, Cloud-Snapshots**: lokal über LAN aktiviert, fast genauso schnell
- **Cloud als Fallback** (nur wenn LAN ausfällt): deutlich langsamer und limitiert — siehe [Cloud vs LAN](#cloud-vs-lan--warum-geschwindigkeit-wichtig-ist) weiter unten für die Zahlen

Der Adapter nimmt immer den schnellsten verfügbaren Kanal. Dauert ein Befehl mal länger, ist meist LAN nicht erreichbar und Cloud ist eingesprungen.

### Szene aktivieren bei ausgeschaltetem Gerät

Eine Szene über das Dropdown auswählen schaltet die LEDs ein und startet den Effekt sofort. Der `control.power`-State kann allerdings ein paar Sekunden hinterherhinken — das Gerät pusht den neuen Power-Zustand via MQTT erst nachdem die Szene läuft, nicht davor. Die LEDs sind also bereits an wenn das Dropdown zurückkommt, `control.power = true` flippt eventuell etwas später. Kein Bug — so schickt Govee die Events.

## Status-Updates

Bei **Lights:**
- **Mit E-Mail und Passwort:** Echtzeit-Push per AWS IoT MQTT, ioBroker zeigt Änderungen sofort
- **Ohne MQTT:** du siehst nur Werte die der Adapter *selbst schreibt* — wenn du etwas über die Govee-App oder eine Fernbedienung änderst, merkt das ioBroker erst beim nächsten LAN-Poll

Bei **Sensoren und Appliances** (kein LAN-Protokoll):
- **App-API-Poll** läuft alle 2 Minuten für Thermometer-Werte (Temperatur, Luftfeuchtigkeit, Batterie)
- **OpenAPI MQTT** liefert Events (lack_water, ice_full, body_appeared, …) sofort wenn der Adapter verbunden ist — siehe `info.openapiMqttConnected`

### Wann `info.online` umspringt

Seit v2.29.0 gilt **eine Regel für jede Geräteart**, in dieser Reihenfolge angewendet.

**Eine Lampe mit aktivierter lokaler Schnittstelle** — die LAN-Antwort entscheidet, mit einem
**90-Sekunden-Fenster**: jede LAN-Erkennung und jede Statusantwort setzt die Uhr zurück; vergehen
90 s ohne Antwort, springt `info.online` auf `false`. Cloud und Push markieren so eine Lampe NICHT
als erreichbar, auch wenn sie aktiv sind — frühere Fassungen ließen das zu, und daraus entstand ein
falsches `online = true` während echter Ausfälle.

Diese Regel überlebt einen Neustart. Der Adapter merkt sich eine Woche lang, dass ein Gerät schon
einmal lokal geantwortet hat — eine Lampe wird also nie nach dem (langsameren, zwischengespeicherten)
Cloud-Bild beurteilt, bloß weil der erste LAN-Suchlauf nach einem Start noch nicht gelaufen ist.
Schaltest du die lokale Schnittstelle in der Govee-App ab, wechselt das Gerät nach dieser Woche auf
den Cloud-Weg, statt für immer grau zu bleiben.

**Ein Gerät hinter einem Govee-Gateway** — Batterie-Sensoren und -Taster. Sie haben keine eigene
Verbindung: Sie wachen auf, funken über die Funkstrecke und schlafen wieder. **Ihr Gateway
entscheidet, ob sie überhaupt erreichbar sein können.** Ein totes Gateway heißt nicht erreichbar;
ein lebendes Gateway allein genügt nicht, denn eine leere Batterie oder ein Gerät außer Reichweite
bleibt stumm, während das Gateway munter weitermeldet. Der positive Beweis bleibt der eigene frische
Messwert des Geräts.

**Ein Gerät, über das Govee selbst berichtet** — Sensoren, Haushaltsgeräte und Lampen ohne lokale
Schnittstelle. Govees Wort entscheidet, in beide Richtungen; ein ausdrückliches „offline" von Govee
gewinnt auch bei stehender Cloud. **Dieses Wort verfällt nach 30 Minuten.** Sonst würde ein Gerät,
das im Dezember einmal etwas gemeldet hat, im November noch als erreichbar gelten, während es in
einer Schublade liegt. Drei Quellen erneuern es: der Konto-Push, der 2-Minuten-Kontoabruf — der seit
v2.30.0 auch dann läuft, wenn die einzigen Cloud-Geräte einer Anlage Lampen sind — und, für eine
Lampe ohne lokale Schnittstelle auf einer Anlage nur mit API-Key (ohne Konto-Login), eine Abfrage
von Govees Gerätezustand alle 20 Minuten (seit v2.32.0; eine Antwort bekam sie erstmals in v2.35.0).
Haushaltsgeräte und Sensoren sind nie Teil dieser Abfrage — siehe die v2.35.0-Notiz unten. Seit
v2.33.0 zählt die eigene Statusmeldung des Geräts 30 Minuten lang mehr als diese Liste: hat eine
Lampe ihren Zustand gerade selbst gemeldet, macht eine Liste, die sie noch als offline führt, sie
nicht grau — Govees Listen-Flag hinkt dem Gerät nachweislich hinterher.

**Über das Gerät hat nie jemand etwas gemeldet** — dann gilt es als nicht erreichbar. Das ist die
ehrliche Antwort ohne Beleg, und sie ist das, was ein ausgestecktes Gerät verdient.

> **Neu in v2.39.0 — der Adapter fragt das Gerät selbst.** Govees Kontoliste sagte in jedem je an ein
> Issue gehängten Diagnosebericht „offline" für jedes WLAN-Licht und Haushaltsgerät (81 von 81
> Abrufen), während die Geräte Befehle ausführten — ein Luftreiniger oder eine Birne ohne lokale
> Schnittstelle galt darum als nicht erreichbar, außer eine halbe Stunde nach einem Schaltvorgang
> oder nachdem die Govee-App sie angestupst hatte (#47). Seit v2.39.0 tut der Adapter, was die App
> beim Öffnen tut: über die Kontoverbindung fragt er ein Gerät, dessen eigene Stimme zehn Minuten
> still war, nach seinem Status. Ein Gerät, das da ist, antwortet binnen einer Sekunde — die Antwort
> ist seine eigene Meldung und hält es erreichbar; ein ausgestecktes Gerät schweigt und wird nach den
> 30 Minuten grau. Braucht das Govee-Konto (E-Mail + Passwort); nichts einzustellen.

> **Behoben in v2.35.2.** Govees Antwort auf die Zustandsabfrage für ein Gerät, das Govee nicht
> erreicht, trägt die Werte des *letzten Kontakts* zusammen mit einem ausdrücklichen „offline" — eine
> ausgesteckte Lampe kam als „eingeschaltet, Helligkeit 100" zurück. Seit v2.35.2 wird aus so einer
> Antwort nur die Erreichbarkeit übernommen; die Werte bleiben, was der Adapter zuletzt vom Gerät
> selbst erfahren hat. Und seit v2.35.1 wartet die Abfrage beim Start nicht mehr hinter dem Laden der
> Szenen-Bibliotheken — mit einem Dutzend Lampen kam sie sieben Minuten nach dem Start.

> **Behoben in v2.35.0.** Govees Zustandsabfrage — die Quelle für Filterlebensdauer, Luftqualität,
> Modus und Stufe eines Haushaltsgeräts und für den Zustand einer Lampe ohne lokale Schnittstelle
> beim Start — wurde seit der ersten Version des Adapters aus dem falschen Feld der Antwort gelesen
> und hat nie einen Wert geliefert (#47). Zwei Folgen für die Erreichbarkeit: eine Lampe ohne lokale
> Schnittstelle auf einer Anlage nur mit API-Key wird jetzt wirklich von der oben beschriebenen
> 20-Minuten-Prüfung erneuert, und Haushaltsgeräte sind aus dieser Prüfung ganz herausgenommen — sie
> würde 72 der 90 Cloud-Aufrufe verbrauchen, die Govee einem Haushaltsgerät am Tag erlaubt, und die
> sind für deine Befehle da. Das `info.online` eines Haushaltsgeräts kommt daher aus Govees
> Kontoliste, aus der eigenen Statusmeldung des Geräts (30 Minuten, siehe v2.33.0) und aus der
> Abfrage beim Start.

> **Behoben in v2.33.0.** Lampen ohne lokale Schnittstelle (gemeldet für die H600D-GU10-Spots, #46)
> sprangen wenige Minuten, nachdem die Govee-App sie lebendig gezeigt hatte, auf nicht erreichbar:
> die Lampe hatte ihren Zustand selbst gemeldet, und Govees Geräteliste sagte weiter offline. Die
> Liste wird alle zwei Minuten gelesen, ihr Flag hinkt dem Gerät hinterher; das eigene Paket der
> Lampe zählt jetzt eine halbe Stunde.

> **Behoben in v2.30.0.** Geräte ohne lokale Schnittstelle wurden als nicht erreichbar angezeigt,
> obwohl sie sich einwandfrei steuern ließen — gemeldet in den Issues #22, #25 und #26 für fünf
> Lampen sowie in #31 und #18 für Sensoren hinter einem Gateway, deren Temperatur und Batteriestand
> die ganze Zeit weiter eintrafen.
>
> Die Ursache: Govee kündigt die Erreichbarkeit in einer eigenen Paketart über den Konto-Push an, und
> der Adapter verwarf die Paketart, bevor irgendetwas sie lesen konnte. Bei Haushaltsgeräten war es
> schlimmer als bloß fehlend — dort zählte nur die *Ankunft* eines Pakets, nie sein Inhalt, sodass
> Govees eigene Nachricht „dieses Gerät ist weg" als Lebenszeichen gewertet wurde.

> **Behoben in v2.29.1.** Eine Lampe ohne lokale Schnittstelle wurde als *nicht* erreichbar angezeigt,
> obwohl sie sich problemlos steuern ließ — der Adapter warf genau die Information weg, die das
> Gegenteil gesagt hätte: Govees Zustandsabruf trägt die Erreichbarkeit des Geräts mit, und niemand
> sah sie an. Jetzt schon.
>
> v2.29.0 hatte dieselbe Lücke anders schließen wollen und die Erreichbarkeit aus der
> Cloud-VERBINDUNG abgeleitet — „die Cloud antwortet und das Konto führt dieses Gerät". Das ist eine
> Aussage über das Konto, nicht über das Gerät: zwei ausgesteckte Streifen wurden als erreichbar
> gemeldet. Ein falsches Grün ist schlimmer als ein falsches Grau, weil es niemandem auffällt. Diese
> Ableitung ist weg.

Praktische Folgen:
- Lampe per Fernbedienung / App ausgeschaltet: ~90 s bis `info.online` auf `false` springt (das Gerät antwortet nicht mehr auf LAN). Der LED-Zustand selbst (`control.power`) flippt sofort via MQTT.
- Recovery nach WLAN-Aussetzer: `info.online` springt ~1 s nach der ersten frischen LAN-Antwort zurück auf `true`.
- Ein Gerät ohne lokale Schnittstelle gilt als nicht erreichbar, sobald Govee das sagt und das Gerät selbst 30 Minuten still war, oder sobald 30 Minuten ohne jede Meldung darüber vergehen — nicht deshalb, weil die Cloud-Verbindung selbst wegbricht.

### Was beim Stoppen des Adapters passiert

Beim Stoppen oder Neustarten der Instanz gehen alle Geräte auf `info.online = false`, der Gruppen-Marker wird zurückgesetzt und `info.devicesOnline` auf `0` — der Objektbaum zeigt damit, was stimmt: gerade wird nichts gelesen. Derselbe Stempel läuft beim nächsten Start noch einmal, **vor** dem ersten Scan, und genau der zählt nach einem Absturz oder Stromausfall: ein Gerät, das beim Stromausfall online war, bleibt nicht mehr für immer grün. Sobald die ersten LAN-Antworten eintreffen, werden die erreichbaren Geräte von selbst wieder grün.

*Behoben in v2.27.0.* Frühere Versionen setzten beim Beenden nur `info.connection` zurück; die Geräte-Marker behielten ihren letzten Wert, jedes Gerät blieb also grün, während der Adapter aus war.

## Cloud vs LAN — warum Geschwindigkeit wichtig ist

| | LAN (UDP) | Cloud REST |
|---|---|---|
| Latenz pro Befehl | ~50 ms | 5–10 Sekunden |
| Rate-Limit | keins | je Gerät: 30 Zustands-/Szenenabrufe pro Minute, 2 Befehle pro Sekunde (Schübe von 6); je Konto: 30 Gerätelisten-Abrufe pro Minute, 12 Befehle pro Sekunde (Schübe von 80) — Govees v2-Zahlen, der Adapter bleibt darunter |
| Tages-Limit | keins | für die v2-API keins dokumentiert — der Adapter führt einen Sicherheitszähler |
| Status-Feedback | sofort (MQTT-Push) | fire-and-forget |

Der Adapter wählt immer LAN wenn verfügbar. Cloud REST ist der Fallback wenn ein Gerät keine lokale API aktiviert hat oder wenn ein bestimmter Befehl (wie Gradient-Toggle) nur über die Cloud existiert.

Wenn du merkst dass Befehle mehrere Sekunden dauern, prüfe das Adapter-Log auf „LAN ✗" — das heißt deine Lampen laufen im Cloud-only-Modus. Aktiviere die lokale API in der Govee Home App für Reaktionszeiten unter 50 ms: siehe [LAN ✗ Troubleshooting](#lan-%E2%9C%97--lights-nicht-im-lokalen-netzwerk-erreichbar) weiter unten.

## Govee-Cloud — Grenzen die wir nicht beheben können

Der Adapter holt Snapshots, Szenen, Geräte-Capabilities und Sensorwerte von Govees Servern und reagiert auf Status-Pushes über AWS IoT MQTT. Govees Cloud-Infrastruktur hat ein paar Eigenheiten die du kennen solltest:

### Verzögerung bei neuen Daten

Eine Änderung in der Govee Home App (neuer Snapshot, umbenannte Szene, neue Capability nach Firmware-Update) ist über die API manchmal sofort sichtbar, manchmal erst nach ein paar Sekunden bis wenigen Minuten. Wenn etwas Erwartetes nicht auftaucht: kurz warten und einen Refresh triggern (`devices.<sku-shortid>.snapshots.refresh_cloud` auf `true` schreiben). Sobald Govee die Daten ausliefert, übernimmt der Adapter sie automatisch.

### Kein Rückkanal für App- und Fernbedienungs-Aktionen

Wenn du in der Govee Home App eine Szene aktivierst, einen Snapshot wiederherstellst, eine Musikfunktion einschaltest oder eine DIY-Szene auswählst, geht dieser Befehl direkt vom Handy ans Gerät — Govee sendet keinen Hinweis "Szene XYZ ist jetzt aktiv" an die Cloud-API oder über MQTT zurück. Der Adapter sieht nur die Folgen (Helligkeit, Farbe, Power, Segmentdaten ändern sich via MQTT-Push), aber NICHT welche Szene oder welcher Snapshot in ioBroker als „aktiv" angezeigt werden müsste.

Das heißt konkret:

- **`control.power`, `control.brightness`, `control.color_rgb`, Segment-States stimmen** — die kommen über MQTT.
- **`scenes.light_scene`, `scenes.diy_scene`, `snapshots.snapshot_cloud`, `music.music_mode` zeigen den letzten Wert den ioBroker selbst gesetzt hat** — sie spiegeln App-/Fernbedienungs-Auswahlen nicht wider.

### Rate-Limit

Govee deckelt API-Aufrufe je Gerät und je Konto (Tabelle oben). Bei mehreren schnellen Aktionen an einem Gerät verteilt der Adapter sie von selbst — seit v2.39.0 hält die Warteschlange eines Geräts nie die Befehle eines anderen auf, und Bibliotheks-Downloads stehen nie vor einem Befehl (bis v2.38.3 deckte EIN globales Fenster von 8 Aufrufen pro Minute alles ab — deshalb wartete die zweite Hälfte eines Gruppen-Schaltvorgangs eine Minute). Antwortet Govee trotzdem mit einem Rate-Limit, erscheint im Log `rate-limited by Govee`, und der Adapter macht von selbst weiter.

### Ein Befehl, den Govee wegen „Gerät offline" ablehnt

Ein Cloud-only-Gerät fällt manchmal für ein, zwei Minuten bei Govees Servern heraus, obwohl es am Strom hängt. Govee lehnt einen Befehl dann mit „Device is offline" ab, und der Datenpunkt wird **nicht** bestätigt — er behält den alten Wert, das Log nennt den Grund. Seit v2.39.0 behält der Adapter den Befehl fünf Minuten und stellt ihn zu, sobald sich das Gerät zurückmeldet (eigene Statusmeldung oder eine Cloud-Antwort mit „online") — der neueste Schreibvorgang je Datenpunkt gewinnt, eine erneut abgelehnte Zustellung wartet auf das nächste Lebenszeichen. Einen Schaltbefehl, den das Gerät bis dahin schon ausführt, bestätigt er, ohne ihn erneut zu senden.

## Wenn etwas nicht stimmt

### Irgendwas läuft schief

Im Adapter den Reiter **Experte** öffnen, auf **Diagnose** drücken, Gerät wählen und den Knopf drücken. Der Adapter erstellt einen Bericht — Capabilities, aktueller State, letzte Log-Zeilen, MQTT-Pakete, die letzten paar Cloud-/App-API-Responses pro Endpoint (Erfolg + Fehler) — und der Browser legt ihn als Datei ab.

Ein [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues) aufmachen, die Datei anhängen, Problem beschreiben. Das löst es meistens. Der Bericht ist anonymisiert und viel zu lang zum Einfügen — deshalb ist er eine Datei.

Was die Datei enthält: Modell, Govee-Geräte-Id, LAN-Adresse, den in der Govee-Home-App vergebenen Namen, die letzten Adapter-Logzeilen und die letzten API-Antworten zu diesem Gerät. Zugangsdaten, Token und Gateway-Geheimnisse werden vor dem Schreiben maskiert; Adressen, E-Mail-Adressen und Gerätenamen ersetzt der Adapter durch gleichbleibende Marken (`name-1`, `address-1`, `mac-1`, …), die nur innerhalb einer Datei gelten.

### Schnellcheck bei typischen Symptomen

| Symptom | Als Erstes prüfen |
|---|---|
| Keine Geräte gefunden | LAN in der Govee Home App aktiviert, richtiges Netzwerk-Interface in den Adapter-Einstellungen |
| Szenen-Dropdown leer | API-Key eingetragen, Adapter einmal neugestartet nach dem Eintragen |
| Segment-Farben ändern sich nicht | API-Key vorhanden, `info.online = true`, Gerät unterstützt Segmente |
| Gruppenordner fehlt oder die Gruppe reagiert nicht | API-Key UND E-Mail und Passwort eingetragen — eine Gruppe braucht beides (siehe [Gruppen](Gruppen)) |
| Status aktualisiert sich nicht | E-Mail und Passwort für MQTT eingetragen, oder akzeptieren dass ohne MQTT nur Adapter-initiierte Änderungen sichtbar sind |

### Konto, API-Key oder Passwort braucht deine Aufmerksamkeit

Manche Probleme kannst nur du beheben — ein erneuter Versuch hilft nicht. Wenn der Adapter auf so eines stößt, sagt er es **einmal**: eine klare Log-Zeile plus eine ioBroker-Benachrichtigung (Glocken-Symbol oben im Admin), statt denselben Fehler alle paar Sekunden zu wiederholen.

| Benachrichtigung | Bedeutung | Was tun |
|---|---|---|
| Konto-Verifizierung ausstehend | Govee verlangt einen (per E-Mail zugesandten) Bestätigungscode, bevor der App-Login funktioniert | Adapter-Einstellungen öffnen — in der Verbindungs-Karte steht das Code-Feld schon bereit (siehe [Einrichtung](Einrichtung)) |
| Cloud-API-Key abgelehnt | der API-Key ist falsch oder abgelaufen | In der Govee Home App einen neuen Key erzeugen und in die Adapter-Einstellungen einfügen |
| Govee-Passwort abgelehnt | der E-Mail/Passwort-Login ist fehlgeschlagen | Passwort in den Adapter-Einstellungen prüfen |

Sobald du die Einstellung korrigierst und der Adapter sich wieder verbindet, löst sich die Benachrichtigung von selbst auf. Vorübergehende Probleme (Timeout, Rate-Limit, WLAN-Aussetzer) werden **nicht** so gemeldet — die werden still im Hintergrund wiederholt.

### LAN ✗ — Lights nicht im lokalen Netzwerk erreichbar

Wenn der Adapter beim Start **LAN ✗** im Log zeigt, hat keines deiner Lights auf den LAN-Discovery-Scan geantwortet. Der Adapter fällt auf Cloud-Steuerung zurück — die funktioniert, ist aber **~100× langsamer** (5–10 s pro Befehl vs ~50 ms über LAN) und von Govee begrenzt (2 Befehle pro Sekunde je Gerät).

**So geht's — lokale API in der Govee Home App aktivieren:**

1. **Govee Home** App auf dem Handy öffnen
2. Gerät antippen → Zahnrad-Icon (oben rechts) → nach unten scrollen
3. **LAN Control** aktivieren (heißt manchmal „Local API")
4. Adapter neustarten — das Gerät sollte innerhalb von 30 Sekunden im LAN auftauchen

Nicht jedes Govee-Modell unterstützt die lokale API. Govees [LAN-kompatible Geräteliste](https://app-h5.govee.com/user-manual/wlan-guide) zeigt die unterstützten Modelle.

Wenn das Gerät in der Liste steht aber trotzdem kein LAN zeigt: sicherstellen dass ioBroker-Server und Govee-Gerät im **selben Netzwerk/Subnetz** sind und UDP-Multicast-Traffic (Port 4001/4002/4003) nicht von Router oder Firewall blockiert wird. Für Lampen in einem gerouteten Netz siehe [Einrichtung](Einrichtung#lampen-in-einem-anderen-subnetz).

### Cloud-Rate-Limit („rate-limited by Govee")

Govee limitiert die Cloud-API je Gerät und je Konto (v2: 30 Zustands-/Szenenabrufe pro Minute und 2 Befehle pro Sekunde je Gerät, 30 Gerätelisten-Abrufe pro Minute und 12 Befehle pro Sekunde je Konto; ein Tageslimit nennt die v2-Doku nicht, der Adapter führt einen Sicherheitszähler von 9 000 Aufrufen pro Tag und 90 je Haushaltsgerät; ein Aufruf, der Govee nie erreicht hat — Name nicht auflösbar, Verbindung abgewiesen —, zählt nicht). Antwortet Govee mit 429 („zu viele Aufrufe“), ist das kein Ausfall — Govee hat geantwortet. Ist die Cloud beim Start deshalb noch nicht verbunden, nennt die Ready-Zusammenfassung den Grund (`rate-limited by Govee — will retry`). Reißt der Adapter seinen eigenen Tageszähler, lässt er weitere Cloud-Aufrufe bis zum täglichen Reset (UTC-Mitternacht) aus: ein Befehl über die Cloud scheitert dann mit „Daily Govee Cloud budget is used up“ und bleibt unbestätigt, LAN läuft weiter. `info.cloudConnected` bleibt dabei unverändert, denn Govee selbst ist erreichbar.

Häufigster Auslöser: `devices.<sku-shortid>.snapshots.refresh_cloud` mehrfach auf `true` setzen — das holt Geräteliste plus ein paar Bibliotheken neu, ~5–7 Cloud-Calls pro Klick. Seit v2.7.0 hängt der Refresh-Button *pro Gerät* unter dessen `snapshots/`-Channel — den alten globalen `info.refresh_cloud_data` gibt es nicht mehr. Bei erreichtem Tageslimit bis zum nächsten Tag warten.

### Govee-Cloud nicht erreichbar

Erreicht der Adapter den Govee-Server nicht (keine Antwort, kein Internet, DNS, Firewall, Zertifikat oder ein Serverfehler 5xx), zählt ein einzelner Fehlschlag noch nicht — Govee verliert öfter einzelne Aufrufe. Scheitert ein zweiter Aufruf mindestens eine Minute nach dem ersten, ohne dass dazwischen einer durchkam, gilt die Cloud als ausgefallen: `info.cloudConnected` und `groups.info.online` werden `false`, das Log meldet einmal „Govee Cloud not reachable since …“, und Lampen ohne LAN halten `info.connection` nicht mehr grün. Mit der ersten angenommenen Antwort wird alles wieder `true` („Govee Cloud reachable again“). Ein Befehl, der Govee nie erreicht hat (Name nicht auflösbar, Verbindung abgewiesen), wird nach 1 und 2 Sekunden erneut gesendet, innerhalb von 10 Sekunden nach dem ersten Versuch — Govee hat ihn nie bekommen, er kann also nicht doppelt schalten. Scheitert er weiter, bleibt er unbestätigt — der Wert steht rot im Objektbaum, so wie ioBroker einen Befehl ohne Rückmeldung zeigt —, und das Log nennt die Ursache in Worten, z. B. `openapi.api.govee.com could not be resolved — DNS problem on this host? (tried 3 times)`. Danach fragt der Adapter das Gerät einmal nach seinem echten Zustand: mit Govee-Konto am nächsten 2-Minuten-Takt über die Kontoverbindung, nur mit API-Key über einen Cloud-Zustandsabruf; der bestätigte Wert ersetzt den roten. Der Adapter löscht dabei nichts; er erkennt einen Ausfall nur an Aufrufen, die ohnehin laufen (Schalten, Szenen, die regelmäßige Abfrage von Lampen ohne LAN).

### App-Version

Die undokumentierten App-API-Endpoints des Adapters (Szenen-/Musik-/DIY-Bibliotheken) brauchen eine aktuelle Govee-App-Version in ihren Headern — Govee rollt gelegentlich eine neue App aus und beginnt einige Wochen später ältere Header abzulehnen. Der Adapter schlägt die aktuelle Version beim Start und einmal täglich im iOS App Store nach und verwendet sie sofort; die im Adapter mitgelieferte Version ist nur der Rückfall, solange die Abfrage noch nicht geantwortet hat. Es gibt nichts einzustellen und keinen Datenpunkt dafür — eine fehlgeschlagene Abfrage ist eine Debug-Logzeile, der Adapter behält die zuletzt bekannte Version.

### Falsche Farbtemperatur-Bereiche oder kaputte Metadaten

Manche Gerätemodelle liefern falsche Metadaten über die Cloud. Der Adapter hat eingebaute Korrekturen für bekannte Fälle. Die Wiki-Seite **[Geräte](Geraete)** listet jeden SKU und welche Korrekturen (falls vorhanden) angewandt werden. Jedes Gerät hat einen `info.tier`-State der zeigt wo das Gerät im Katalog steht (`verified` / `reported` / `seed` / `unknown`) — komplette Übersicht auf der [Datenpunkte](Datenpunkte)-Seite.

Wenn dein Gerät einen falschen Farbtemperatur-Slider zeigt, sich seltsam verhält oder gar nicht in der Liste steht: einen Bericht aus dem Reiter **Experte** an ein [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues) hängen — das nächste Release kann den Fix einbauen.
