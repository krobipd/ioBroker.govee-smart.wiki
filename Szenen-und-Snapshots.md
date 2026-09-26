[English](Scenes-and-Snapshots) | **Deutsch**

# Szenen und Snapshots

> *Diese Seite ist für **Govee Lights**. Sensoren und Appliances haben keine Szenen — siehe [Sensoren und Appliances](Sensoren-und-Appliances).*

## Szenen

### Woher kommen die Szenen

Das Dropdown `scenes.light_scene` listet alle Szenen die für *dieses Gerätemodell* verfügbar sind. Die Liste kommt aus der **Govee Cloud API** — dafür brauchst du einen **API-Key**. Einmal geladen, wird die Liste lokal gecached — keine Cloud-Calls bei späteren Starts.

Bei Geräten mit Segmenten (die meisten LED-Strips) läuft die Aktivierung **lokal** per LAN — schnell und nach dem ersten Laden auch offline. Bei Birnen, Curtain Lights, Christmas Strings und anderen Pixel-Matrix-Geräten laufen komplexe Szenen über die Cloud — gleiches Ergebnis, nur 2–5 s Verzögerung bei der ersten Aktivierung. Diese Modelle brauchen Befehle, die nur über die Cloud funktionieren — der Adapter routet sie deshalb direkt über die Cloud (eingestellt per-SKU in `devices.json`).

### Warum das Dropdown leer sein kann

- **Kein API-Key** — die Liste braucht die Cloud, auch wenn die Aktivierung es nicht tut
- **Erster Cloud-Load fehlgeschlagen** (Rate-Limit, Netzwerkstörung) — Adapter neu starten, er probiert's nochmal
- **Gerät hat tatsächlich keine Szenen** — manche Modelle nicht

Das Dropdown selbst wird aus den Cloud-Capabilities des Geräts angelegt — es taucht also schon beim ersten Start mit `"---"` auf während die Szenen-Liste im Hintergrund geladen wird, kein Adapter-Neustart nötig.

### Szenen-Varianten (A, B, C, D)

Viele Szenen kommen in mehreren visuellen Versionen. Der Adapter listet jede Variante einzeln: `"Aurora-A"`, `"Aurora-B"` und so weiter. Nimm die, die dir gefällt.

### Szenen-Geschwindigkeit

Manche Szenen unterstützen eine Geschwindigkeitsregelung. Für die erscheint ein **`scenes.scene_speed`**-Slider (0 = langsamste, höher = schneller).

**Wichtig:** Die Geschwindigkeit zu setzen ändert *nicht* die aktuell laufende Szene. Erst die Geschwindigkeit setzen, dann die Szene im Dropdown erneut auswählen — die Geschwindigkeit greift bei der nächsten Aktivierung.

### DIY-Szenen

Selbst erstellte Szenen aus der Govee Home App erscheinen im separaten Dropdown **`scenes.diy_scene`**. Gleiche Regeln: aus der Cloud geladen, lokal aktiviert.

## Music Mode

Music Mode ist ein weiterer Licht-Modus — ihn auszuwählen setzt das Szenen-Dropdown zurück, genau wie der Wechsel zwischen Szenen und Snapshots. Aktiviert über `music.music_mode`, hört das Gerät über sein eingebautes Mikrofon.

| State | Was er tut |
|---|---|
| `music_mode` | Welcher Effekt (Energic, Spectrum, Rolling, Rhythm, ...) |
| `music_sensitivity` | Mikrofon-Empfindlichkeit 0–100 |
| `music_auto_color` | Automatischer Farbwechsel ein/aus |

## Dropdown-Reset

Eine Lampe kann immer nur in **einem Modus** gleichzeitig sein. Ein Moduswechsel setzt die anderen Dropdowns auf `"---"` zurück:

- Eine **Szene** auswählen setzt Musik und beide Snapshot-Dropdowns zurück
- Einen **Music Mode** auswählen setzt Szenen und Snapshots zurück
- **Farbe oder Farbtemperatur** ändern setzt alle Modi-Dropdowns zurück
- **Gerät ausschalten** (über ioBroker oder die Govee Home App) setzt alle Modus-Dropdowns zurück — ein ausgeschaltetes Gerät spielt keine Aurora-A

`"---"` im Dropdown heißt: "dieser Modus ist gerade nicht aktiv". Das ist Status, kein Fehler.

## Snapshots — die zwei Arten

Es gibt **zwei verschiedene** Snapshot-Systeme im State-Tree, und sie sind **nicht das Gleiche**. Das ist der meistverwirrte Punkt, deshalb hier die Kurzfassung:

| Art | Datenpunkt | Wird erstellt | Speichert |
|---|---|---|---|
| **Cloud-Snapshot** | `snapshots.snapshot_cloud` | In der Govee Home App | Kompletter Zustand inkl. Szenen, Effekten, Segmenten |
| **Lokaler Snapshot** | `snapshots.snapshot_local` | Von diesem Adapter | Sichtbarer Zustand (Power, Helligkeit, Farbe, Segment-Farben) |

### Cloud-Snapshots

Diese "aktuellen Zustand speichern"-Buttons in der Govee Home App? Genau die landen in `snapshots.snapshot_cloud`. Du erstellst sie in der App, der Adapter zeigt sie als Liste an, und mit der Auswahl spielst du den Zustand wieder auf dem Gerät ab.

- **Braucht:** API-Key (die Liste kommt aus der Cloud)
- **Aktivierung:** Lokal über LAN wenn möglich, Cloud als Fallback
- **Cloud-Snapshots kannst du in ioBroker nicht erstellen oder löschen** — das geht nur in der App
- **Neuen Snapshot in der Govee Home App angelegt?** Schreib `true` auf `devices.<sku-shortid>.snapshots.refresh_cloud` — der Adapter lädt Szenen- und Snapshot-Listen *plus* Szenen-/Music-/DIY-Bibliotheken für genau dieses Gerät neu, neue Govee-Szenen und Snapshots tauchen also auch ohne Neustart auf

### Lokale Snapshots

Lokale Snapshots werden von *diesem Adapter* erstellt und verwaltet. Sie liegen auf deinem ioBroker-Server und sind unabhängig von der Govee Cloud.

**Beim Gerät gespeichert, im `iob backup` / BackItUp enthalten.** Seit v2.37.0 liegen die lokalen Snapshots eines Geräts an seinem eigenen Geräte-Objekt (`govee-smart.0.devices.<sku-shortid>`, Feld `native.localSnapshots`) — wohin das Gerät geht, gehen seine Snapshots mit, und das normale ioBroker-Backup (`iob backup`) wie BackItUp packen sie mit jedem anderen Objekt ein. v2.11.0–v2.36.0 hielten sie als Dateien in einem Ordner `snapshots` ganz oben im Objektbaum, Versionen vor v2.11.0 unter `iobroker-data/govee-smart.0/snapshots/` ausserhalb des Backup-Scope; der erste Start von v2.37.0 holt, was an beiden Orten liegt, an die Geräte-Objekte und entfernt den Ordner (Log-Zeile `Local snapshots moved into their device objects ...`).

**Vier Datenpunkte arbeiten zusammen:**

| Datenpunkt | Reinschreiben | Was passiert |
|---|---|---|
| `snapshots.snapshot_save` | String, z.B. `"Abend Warm"` | Adapter nimmt den aktuellen Zustand und speichert ihn unter diesem Namen |
| `snapshots.snapshot_local` | Dropdown | Namen auswählen = Zustand wiederherstellen |
| `snapshots.snapshot_delete` | String mit dem Namen | Adapter löscht diesen lokalen Snapshot |
| `snapshots.snapshot_cloud` | Dropdown | Nicht verwandt — das ist das **Cloud**-Dropdown |

**Ablauf-Beispiel — einen Look speichern der dir gefällt:**

1. Lampen so einstellen wie du sie willst (Helligkeit, Farbe, Segment-Farben)
2. In ioBroker Objekte `"Abend Warm"` in `snapshots.snapshot_save` schreiben
3. Der neue Name taucht in `snapshots.snapshot_local` auf
4. Später auswählen = Zustand wird wiederhergestellt

**Was lokale Snapshots speichern:**

- Power an/aus
- Helligkeit
- Farbe (RGB)
- Farbtemperatur
- Pro Segment Farbe und Helligkeit

**Was nicht:**

- Szenen / DIY-Szenen (das sind Modi, keine Farben)
- Music Mode
- Gradient-Toggle

Wenn du eine *Szene* für schnellen Abruf speichern willst, nimm einen **Cloud-Snapshot** — den erstellst du in der Govee Home App. Lokale Snapshots halten den **sichtbaren Farbzustand** fest, den du mit LAN-Befehlen selbst bauen kannst.
