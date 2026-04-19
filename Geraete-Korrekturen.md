[English](Device-Quirks) | **Deutsch**

# Geräte-Korrekturen

Nicht alle Govee-Geräte sagen die Wahrheit über sich selbst. Ein "Quirk" (wörtlich: Eigenart) ist eine SKU-spezifische Korrektur, die falsche Metadaten überschreibt bevor der Adapter den State-Tree für das Gerät baut. Du musst diese Seite fast nie anfassen — der Adapter bringt Korrekturen für alle Fälle mit, die schon gemeldet wurden. Wenn du aber auf einen neuen Fall stößt, kannst du hier selbst korrigieren ohne auf ein Release zu warten.

## Was schiefgeht

Zwei Arten von schlechten Daten aus Govee's APIs treten oft genug auf, um sie zu behandeln:

**Falscher Farbtemperatur-Bereich.** Die Platform API behauptet gern, eine Glühbirne könne `2000–9000 K`. Echte Geräte decken meist `2700–6500 K` oder ähnlich ab. Ohne Korrektur hast du einen Slider, dessen Ränder das Gerät stillschweigend ignoriert (oder schlimmer: auf den nächsten echten Wert klemmt, sodass "6800 K" und "8000 K" gleich aussehen).

**Kaputte Platform-Metadaten.** Für manche SKUs liefert die Cloud API Ergebnisse, die zwar parsen aber Müll sind — Capability-Listen die nicht zum Gerät passen, null Segmente auf einem Strip der welche hat, Szenen-Arrays die ins Nichts zeigen. Sauberer: die Cloud API für diese Geräte komplett überspringen und als LAN-only behandeln.

## Eingebaute Quirks (wird mit dem Adapter ausgeliefert)

| SKU | Art | Korrektur |
|---|---|---|
| H60A1 | `colorTempRange` | 2200–6500 K |
| H6022 | `colorTempRange` | 2700–6500 K |
| H6003 | `brokenPlatformApi` | Cloud API überspringen |
| H6053 | `brokenPlatformApi` | Cloud API überspringen |
| H6102 | `brokenPlatformApi` | Cloud API überspringen |
| H6119 | `brokenPlatformApi` | Cloud API überspringen |
| H6141 | `brokenPlatformApi` | Cloud API überspringen |
| H6159 | `brokenPlatformApi` | Cloud API überspringen |
| H617C | `brokenPlatformApi` | Cloud API überspringen |
| H617E | `brokenPlatformApi` | Cloud API überspringen |
| H617F | `brokenPlatformApi` | Cloud API überspringen |

Die greifen automatisch — nichts zu konfigurieren. Die Liste wächst mit jedem Release, wenn neue Meldungen kommen.

## Brauchst du eine Community-Korrektur?

Anzeichen dass ein Gerät eine braucht:

- Der **Farbtemperatur-Slider** hat einen Bereich der offensichtlich falsch wirkt (z.B. `2000–9000 K` für eine normale Glühbirne) und die Ränder ändern die sichtbare Farbe nicht
- Szenen oder Segmente tauchen bei einer bestimmten SKU nie im State-Tree auf, obwohl das Gerät sie in der Govee Home App unterstützt
- `info.diagnostics_result` für das Gerät zeigt auffällige Capability-Daten

Trifft nichts davon zu, brauchst du diese Seite nicht.

## Eigenen Quirk ergänzen

### Wohin die Datei gehört

Eine einfache JSON-Datei im Daten-Verzeichnis des Adapters:

```
/opt/iobroker/iobroker-data/govee-smart.0/community-quirks.json
```

Dieses Verzeichnis übersteht Adapter-Updates und liegt außerhalb von `node_modules`. Im Adapter-Paket liegt eine Vorlage mit leerem `quirks`-Objekt — die kannst du kopieren oder die Datei von Hand anlegen.

### Format

```json
{
  "version": 1,
  "quirks": {
    "H6ABC": { "colorTempRange": { "min": 2700, "max": 6500 } },
    "H6DEF": { "brokenPlatformApi": true }
  }
}
```

- Schlüssel unter `quirks` sind **Govee-SKU-Codes** — der `H...`-Code auf dem Gerät oder der Verpackung
- SKU-Vergleich ist **ohne Rücksicht auf Groß/Kleinschreibung** (`h6022` und `H6022` sind gleich)
- `version` ist nur informativ (bei Änderungen hochzählen, hauptsächlich für dich selbst)

### Verfügbare Optionen

| Option | Typ | Wirkung |
|---|---|---|
| `colorTempRange` | `{ min, max }` in Kelvin | Ersetzt den Farbtemperatur-Bereich aus der API. Wirkt auch auf die `min`/`max`-Metadaten des States, damit vis / Admin-Slider richtig angezeigt werden. |
| `brokenPlatformApi` | `boolean` | Bei `true` überspringt der Adapter die Platform API für diese SKU komplett. Das Gerät funktioniert trotzdem — es wird per LAN gefunden und direkt gesteuert, nur ohne Cloud-Capabilities, Szenen oder Snapshots. |

Community-Einträge **überschreiben** eingebaute Quirks derselben SKU. Willst du einen eingebauten Quirk *deaktivieren*, trag die SKU mit leerem Objekt `{}` ein.

### Änderungen übernehmen

Die Datei wird einmal beim Adapter-Start gelesen. Nach einer Änderung die `govee-smart`-Instanz neu starten — die Korrekturen greifen beim nächsten Discovery-Durchlauf.

### Wenn die Datei kaputt ist

Ist das JSON fehlerhaft, loggt der Adapter den Parse-Fehler auf `info` und macht mit den eingebauten Quirks weiter. Der Adapter stürzt dadurch nicht ab. Zur Fehlersuche:

1. Log-Level der Instanz in ioBroker Admin auf `debug` setzen
2. Instanz neu starten
3. Im Log nach `Loaded N community quirks` oder einem Parse-Fehler schauen

## Neuen Fall melden

Eingebaute Quirks helfen allen — sie kommen mit dem Adapter, nicht jeder User muss seine eigene Datei pflegen. Wenn du eine Korrektur für eine bestimmte SKU bestätigt hast, meld sie bitte, damit sie eingebaut werden kann.

**Was du mitschicken solltest:**

1. In ioBroker Objekte das betroffene Gerät aufmachen
2. **`info.diagnostics_export`** auf diesem Gerät drücken
3. Das komplette JSON aus **`info.diagnostics_result`** (read-only String-State) kopieren
4. Ein [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues) aufmachen
5. JSON einfügen, schreiben was falsch ist (beobachtet vs. erwartet) und welcher `community-quirks.json`-Eintrag es für dich behoben hat

Der Diagnostics-Export enthält bereits alles Nötige — SKU, rohe Capabilities, angewendete Quirks, Geräte-Zustand. Das reicht, um im nächsten Release einen eingebauten Quirk auszuliefern.
