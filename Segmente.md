[English](Segments) | **Deutsch**

# Segmente

> *Diese Seite ist für **Govee Lights** mit Segment-Unterstützung (LED-Strips, Panels, Glide-Lights). Für Sensoren und Appliances siehe [Sensoren und Appliances](Sensoren-und-Appliances).*

LED-Strips bestehen aus **Segmenten** — einzeln ansteuerbare Farbzonen. Ein 3-Meter-Strip hat vielleicht 15 davon; längere Strips entsprechend mehr.

## Was du brauchst

- Einen **API-Key** — die Segment-Definitionen kommen aus der Govee Cloud
- Das Gerät muss per **LAN** erreichbar sein (`info.online` prüfen)
- Segment-Farben setzen im Scene-, Gradient- oder Music-Modus funktioniert — der Adapter schaltet automatisch vorher in den Farbmodus, praktisch ohne Verzögerung

Eine Ausnahme ist die Deckenleuchte H60A6: Sie nimmt Segmente nur über den **Govee-Account** an, nicht über LAN. Segment 0 bis 11 sind ihr Ring, Segment 12 ist das Hauptlicht. Den Assistenten gibt es für sie nicht.

## Warum die Anzahl manchmal falsch ist

Govee Cloud liefert oft falsche Werte:

- **Zu wenig:** Cloud sagt 15, der Strip hat tatsächlich 20 (typisch bei langen Strips)
- **Selbstwiderspruch:** Cloud meldet 10 für Helligkeit *und* 15 für Farbe in derselben Antwort (z.B. H70D1 Eiszapfen)

Der Adapter fängt beides ab:

- Startet mit dem kleineren Wert (konservativer Default)
- Lernt die echte Anzahl aus MQTT-Pushes und **korrigiert nach oben**, sobald das Gerät die Wahrheit zeigt
- Speichert die gelernte Anzahl dauerhaft — übersteht Neustarts

Meistens musst du gar nichts tun. Ein Segment einmal auf eine Farbe setzen, dann kommt die echte Anzahl kurz darauf per MQTT rein.

## Der Segment-Erkennungs-Assistent

Wenn du die Länge *jetzt sofort* messen willst, oder einen **gekürzten Strip mit Lücken** hast, nimm den Assistenten.

**Wo:** Adapter-Einstellungen → Reiter **Experte** → Knopf **Segment-Erkennung**.

**So:**

1. Den LED-Strip aus dem Dropdown wählen (nur Geräte die online sind)
2. **Messung starten** klicken — das erste Segment blitzt hellweiß, alle anderen gehen aus
3. Auf den Strip schauen:
   - Leuchtet an der richtigen Stelle? → **Leuchtet**
   - Dunkel an dieser Position? → **Dunkel (Lücke)**
   - Strip endet hier, nichts leuchtet mehr? → **Fertig — Strip zu Ende**
4. Pro Segment wiederholen. Der Assistent misst die echte Länge und erkennt Lücken automatisch.
5. **Prüfen:** die gemessene Karte erscheint als Raster. Eine Zelle anklicken, um Leuchtet/Lücke zu wechseln, falls eine Antwort falsch war, dann **Übernehmen** — oder **Nochmal messen**.
6. Fertig — Segmentzahl und Lücken werden in den State-Tree geschrieben und dauerhaft gespeichert.

Wer die Karte während einer Messung verlässt (Reiter wechseln, Einstellungen schließen), bricht sie ab; der Strip bekommt seine Farben zurück.

Die Frage der laufenden Session („Segment 7 — sichtbar? / dunkel? / Ende des Strips?") steht in der Assistenten-Karte selbst; einen Datenpunkt dafür gibt es nicht.

Die Session bricht nach 5 Minuten Inaktivität ab und stellt die vorherigen Farben wieder her.

## Gekürzte Strips (Manual Mode)

Physisch gekürzte oder defekte Segmente brauchen eine **manuelle Liste** der tatsächlich vorhandenen Indices. Der Assistent schreibt das wenn du irgendwo in der Mitte "Nein" antwortest:

- `segments.manual_mode` = `true`
- `segments.manual_list` = z.B. `"0-8,10-14"` (Segment 9 ist weg)

Du kannst diese States auch von Hand setzen ohne Assistent. Formate für `manual_list`:

| Wert | Bedeutung |
|---|---|
| `0-9` | Segmente 0 bis 9 |
| `0-8,10-14` | Segmente 0-8 und 10-14, Segment 9 überspringen |
| `0,1,2,3,4` | Gleich wie `0-4` |

`manual_mode` wieder auf `false`, dann wird der Strip wieder als zusammenhängend behandelt.

## Batch-Befehle

20 Segmente einzeln setzen bedeutet 20 State-Writes. Stattdessen einen String an `segments.command` schreiben:

**Format:** `segmente:farbe:helligkeit`

| Befehl | Wirkung |
|---|---|
| `all:#ff0000:50` | Alle Segmente rot, 50% Helligkeit |
| `1-5:#00ff00` | Segmente 1-5 grün, Helligkeit unverändert |
| `0,3,7:#0000ff:80` | Segmente 0, 3 und 7 blau, 80% |
| `all::30` | Helligkeit auf 30%, Farbe unverändert (die `::` beachten) |
| `2-4:ff8800` | `#` ist optional |

Indices starten bei 0. Indices über der echten Anzahl werden übersprungen; ein Befehl ohne einen einzigen gültigen Index wird abgewiesen (nicht bestätigt). Mindestens Farbe *oder* Helligkeit muss angegeben sein.
