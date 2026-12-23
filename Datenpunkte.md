[English](State-Tree) | **Deutsch**

# Datenpunkte

Übersicht, welche Datenpunkte wo landen. Der Adapter legt nur die Kanäle und States an, die das jeweilige Gerät tatsächlich unterstützt — ein Thermometer bekommt keinen `control`-Kanal, eine Lampe kein `sensor`. Der Baum unten ist also der **Maximalfall**; deine Instanz ist eine Teilmenge.

## Adapter-Root

```
govee-smart.0.
├── info.connection                  (der Adapter arbeitet — true, solange mindestens ein Gerät antwortet; ohne Geräte: solange der LAN-Empfang steht)
├── info.mqttConnected               (AWS IoT MQTT — Statuspush für Lights)
├── info.cloudConnected              (Cloud REST API — Capabilities, Szenen, Fallback)
├── info.openapiMqttConnected        (OpenAPI MQTT — Events für Sensoren/Appliances)
├── info.devicesTotal                (wie viele Geräte der Adapter kennt)
├── info.devicesOnline               (wie viele davon gerade erreichbar sind)
├── info.devicesAllOnline            (true nur, solange jedes bekannte Gerät erreichbar ist)
├── info.verificationPending         (true, solange Govee auf einen Bestätigungscode wartet)
├── info.manualSyncDevices         (Schalter — `true` schreiben holt die Geräteliste frisch von Govee)
├── devices.<sku-shortid>.…          (ein Ordner pro Gerät, siehe unten)
└── groups.…                         (Gruppen aus der Govee Home App, nur mit MQTT-Credentials)
```

`<sku-shortid>` ist der Govee-Produktcode, ein Bindestrich und die letzten vier Zeichen der Geräte-ID, z.B. `h61be-1d6f` (seit v3.0.0; bis v2.41.0 mit Unterstrich — der erste Start von v3.0.0 zieht jeden Baum einmal um, samt Werten, Aufzeichnungs-Einstellungen, Räumen, Funktionen und Aliasen). Enden zwei Geräte eines Modells auf dieselben vier Zeichen, bekommt das zweite seine ganze Geräte-ID. Ordner-IDs sind stabil; eine Umbenennung in der Govee-App ändert den Anzeigenamen des Geräts — `info.name` und das Geräteobjekt selbst — nie die Ordner-ID. Seit v2.38.0 erreicht das auch ein Gerät, das schon da ist: der App-Name ist der Name, den der Adapter für das Gerät führt, deshalb wird eine Umbenennung im ioBroker-Objektbaum beim nächsten Start zurückgesetzt. Umbenannt wird in der Govee-Home-App — oder per Alias unter `0_userdata`.

### Die drei Summen-Datenpunkte

`devicesTotal` / `devicesOnline` / `devicesAllOnline` ersparen dir, jeden Geräte-Ordner aufzuklappen, nur um zu sehen, ob etwas ausgefallen ist — und geben einer Automatisierung einen Datenpunkt zum Beobachten („melde mir, wenn nicht mehr alles erreichbar ist"). Sie werden in derselben 20-Sekunden-Runde neu berechnet, die auch das `info.online` jedes einzelnen Geräts neu bewertet; die Summe kann den Einzelwerten also nicht widersprechen.

Zwei Details, die dazugehören:

- Gezählt werden nur echte Geräte. **Gruppen** aus der Govee Home App tragen denselben `info.online`-Marker, sind aber keine physischen Geräte und bleiben deshalb draußen — sonst stünde dort eine höhere Zahl, als du tatsächlich besitzt.
- Beim Stoppen des Adapters gehen `devicesOnline` auf `0` und `devicesAllOnline` auf `false`, **`devicesTotal` bleibt aber stehen**: wie viele Geräte es gibt, ändert sich nicht dadurch, dass gerade niemand hinsieht.

## Lights

```
devices.h61be-1d6f.
├── info.name / .model / .serial / .ip
├── info.online / .type
├── info.tier                        (Katalog-Status des Modells — siehe "Vertrauensstufe" unten)
├── control.power / .brightness / .color_rgb / .color_temperature
├── control.gradient_toggle          (nur wenn das Gerät es kann)
├── control.dream_view_toggle        (nur bei Geräten mit Govees DreamView)
├── control.nightlight_toggle        (nur bei Geräten mit Nachtlicht)
├── control.nightlight_scene         (Nachtlicht-Szene — Dropdown, dieselben Geräte)
├── control.scene                    (voreingestellte Szenen des Modells — Dropdown, nur wo Govee sie meldet)
├── control.main_light_toggle / .background_light_toggle   (Kombi-Leuchten, z. B. Deckenventilator-Licht)
├── control.pillar_light_toggle / .base_light_toggle       (Stehleuchten mit zwei Leuchtteilen)
├── control.fan_toggle / .fan_speed_mode / .reverse_airflow_toggle   (die Ventilator-Hälfte eines Deckenventilator-Lichts)
├── scenes.light_scene               (Govee-Preset-Szenen — Dropdown)
├── scenes.diy_scene                 (DIY-Szenen aus der Govee Home App)
├── scenes.scene_speed               (nur wenn mindestens eine Szene Speed unterstützt)
├── music.music_mode                 (Energic / Spectrum / Rolling / Rhythm)
├── music.music_sensitivity / .music_auto_color
├── snapshots.snapshot_cloud         (Govee-App-Snapshots)
├── snapshots.snapshot_local         (vom Adapter gespeicherte Snapshots)
├── snapshots.snapshot_save / .snapshot_delete   (Name schreiben zum Speichern/Löschen lokaler Snapshots)
├── snapshots.refresh_cloud          (`true` schreiben, um Szenen/Snapshots/Bibliotheken aus der Govee Cloud neu zu laden)
├── laser.power / .brightness / .pattern_red / .pattern_green / .pattern_blue   (Projektor H7073, braucht einen Govee-Account)
├── laser.breathing / .breathing_speed / .orbit / .orbit_speed
├── aurora.power / .brightness / .flow_speed
├── aurora.colors / .color_change / .color_change_speed   (eine bis acht Farben als #rrggbb, mit Komma getrennt)
└── segments.count / .command        (Per-Segment Farbe und Helligkeit, siehe Segmente-Seite)
    └── segments.0 / .1 / …          (ein Kanal pro Segment, mit .color und .brightness)
```

## Sensoren und Appliances

```
devices.h5179-3c1b.
├── info.name / .model / .serial / .online
├── info.gateway                                          (nur bei Sensoren über ein Govee-Gateway — zeigt das Gateway statt eines leeren IP-Feldes)
├── info.tier                                             (Katalog-Status des Modells, wie bei Lights)
├── control.power / .target_temperature / .humidity / .work_mode / .mode_value / …   (nur was das Gerät freigibt)
├── control.oscillation_toggle                            (Ventilatoren, die schwenken können)
├── control.warm_mist_toggle                              (Luftbefeuchter, die das Wasser vor dem Vernebeln erwärmen)
├── sensor.temperature / .humidity / .battery / .co2      (nur wenn das Gerät sie meldet)
├── sensor.air_quality / .filter_life_time                (Luftreiniger)
└── events.lack_water_event / .ice_full_event / .body_appeared_event / …   (nur wenn das Gerät solche sendet)
```

Sensoren und Appliances haben kein LAN-Protokoll — Werte kommen alle 2 Minuten aus der App-API, Events sofort über den OpenAPI-MQTT-Broker (wenn verbunden).

## Gruppen

```
groups.
├── info.online                      (true wenn die Cloud-Verbindung steht)
└── basegroup-1311.
    ├── info.online                  (true, solange jedes Mitglied erreichbar ist)
    ├── info.name / .members / .membersUnreachable
    ├── control.power / .brightness / .color_rgb / .color_temperature   (Fan-Out auf Mitglieder)
    ├── scenes.light_scene           (Schnittmenge aller Mitglieder)
    └── music.music_mode             (Schnittmenge aller Mitglieder)
```

`basegroup-<id>` ist eine Gruppe aus der Govee Home App. Der Adapter bildet die Capability-Schnittmenge der Mitglieder und legt nur States an, die alle Mitglieder beherrschen — keine halb-funktionierenden Befehle.

## Konventionen

- **Hot Path** (`power`, `brightness`, `color_rgb`, `color_temperature`) geht über LAN, sobald LAN erreichbar ist.
- **Farbmodus:** ein Licht ist entweder im Farb- oder im Farbtemperatur-Modus und meldet, in welchem. Im Farbmodus trägt `color_rgb` die Farbe und `color_temperature` ist leer (`null`), im Farbtemperatur-Modus umgekehrt. Manche Modelle stellen eine Farbtemperatur über die Govee-App als Weißton ein — der Adapter erkennt diese Weißtöne und füllt dann beide.
- **Cloud-only** Datenpunkte fallen auf Cloud REST zurück, wenn LAN die Capability nicht beherrscht (Szenen werden lokal aktiviert wo möglich, siehe [Szenen und Snapshots](Szenen-und-Snapshots)).
- **Sensor- und Event**-Datenpunkte sind read-only — Schreiben wird ignoriert.
- **Leere Kanäle** werden automatisch entfernt. Wenn du `scenes/` nicht siehst, exponiert dein Gerät keine Szenen-Capabilities zur Cloud.

## Vertrauensstufe und Diagnosebericht

Jedes Gerät zeigt den Katalog-Status seines Modells im `info`-Kanal:

| Datenpunkt          | Typ      | Was er tut                                                                                          |
|---------------------|----------|-----------------------------------------------------------------------------------------------------|
| `info.tier`         | String   | Ob dein Modell `verified` / `reported` / `seed` / `unknown` ist (Tabelle unten).                     |

> *Verschoben in v3.3.0.* Bis v3.2.1 stand der Status als `diag.tier` in einem eigenen Kanal `diag`. Der
> erste Start von v3.3.0 verschiebt ihn nach `info.tier` — Aufzeichnung, Aliase, Räume und Funktionen ziehen
> mit — und entfernt den Kanal `diag`. Skripte, die `diag.tier` lesen, müssen angepasst werden.

**Der Bericht ist ein Download, nie ein Datenpunkt** — seit v3.2.0 wird nicht einmal mehr der
Zeitpunkt des letzten Berichts geschrieben (`diag.lastExport` wird beim ersten Start entfernt). Nur der
Reiter **Experte** dorthin: auf **Diagnose** drücken, Gerät wählen, Knopf drücken — der Browser legt
die Datei ab. Diese Datei dann an ein GitHub-Issue anhängen; das Formular für Geräte-Unterstützung fragt
genau danach.
In der Instanz bleibt nichts liegen: seit v2.37.0 speichert der Adapter keine Kopie eines Berichts
(v2.29.0–v2.36.0 schrieben jeden zusätzlich in einen Ordner `diagnostics` ganz oben im Objektbaum;
dieser Ordner samt Dateien wird beim ersten Start von v2.37.0 entfernt).

Den Knopf `diag.export` je Gerät gibt es seit v2.31.0 nicht mehr — er war der Umweg zur selben Datei
(Zustand umschalten, dann die Datei suchen) und konnte einen Fehlschlag nur ins Log melden.
Bestehende Installationen räumen ihn beim Start selbst weg.

Der Bericht enthält die Geräte-Funktionen und aktuellen Werte, die echten Datenpunkte mit Typ und
Rolle, die kürzliche Aktivität, was deine letzten Befehle bewirkt haben, die letzten Antworten von
Govee (auch Fehler) und auf welchem ioBroker das läuft. So gebaut, dass eine angehängte Datei
reicht, um ein Problem zu finden oder ein neues Modell einzupflegen — niemand braucht Zugriff auf
dein ioBroker.

**Er ist anonymisiert.** Adressen (auch die Zahlform, in der Govee die LAN-Adresse eines Geräts meldet),
E-Mail-Adressen, Geräte- und Gruppennamen, deine eigenen Snapshot- und DIY-Namen, WLAN-Namen,
Govee-Konto-Topics und Hardware-Kennungen werden durch gleichbleibende Marken ersetzt (`address-1`,
`name-1`, `wifi-1`, `GA/topic-1`, `mac-1`, …); Govees eigene Szenennamen bleiben lesbar. Zugangsdaten
werden ganz entfernt, nicht markiert. Derselbe echte Wert bekommt *innerhalb einer Datei* immer dieselbe
Marke, der Bericht bleibt also nachvollziehbar; zwischen zwei Dateien sind die Marken **nicht** vergleichbar.

> *Geändert in v2.29.0.* `diag.result` trug den ganzen Bericht als Text — rund 68.000 Zeichen, über
> GitHubs Grenze für den Issue-Text, er passte also nicht mehr dorthin, wofür er gedacht war. Der
> Datenpunkt wird beim ersten Start nach dem Update automatisch entfernt. Skripte, die ihn lesen,
> müssen angepasst werden.

> *Umbenannt in v2.1.1.* Frühere Installs hatten `info.diagnostics_export` / `info.diagnostics_result` / `info.diagnostics_tier`. Der Adapter räumt die alten Datenpunkte beim ersten Start automatisch auf.

### Tier-Labels (info.tier)

| Tier         | Bedeutung                                                                |
|--------------|--------------------------------------------------------------------------|
| **verified** | Auf echter Hardware bestätigt.                                           |
| **reported** | Community-Report, wird wie verified behandelt.                           |
| **seed**     | Ungetestet. Korrekturen, die der Katalog für das Modell mitbringt, gelten trotzdem. Im Reiter Experte einen Bericht erzeugen und die Datei an ein GitHub-Issue anhängen, damit das Modell aufsteigen kann. |
| **unknown**  | SKU steht noch nicht im Katalog. Im Reiter Experte (Diagnose) einen Bericht erzeugen und die Datei an ein GitHub-Issue anhängen. |
