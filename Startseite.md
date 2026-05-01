[English](Home) | **Deutsch**

# ioBroker.govee-smart Wiki

Diese Wiki ist für **Benutzer des Adapters** geschrieben, nicht für Entwickler. Hier steht was nicht schon aus dem State-Tree selbsterklärend ist.

## Was ist neu in v2.1.0 (2026-05-01)

- **2FA-Login-Flow** für Govee-Konten mit E-Mail-Verifizierung — siehe [Einrichtung → Zwei-Faktor-Verifizierung](Einrichtung#zwei-faktor-verifizierung).
- **`info.diagnostics_tier` pro Gerät** (verified / reported / seed / unknown) — komplettes Layout auf der [Datenpunkte](Datenpunkte)-Seite.
- **`info.online` wird jetzt für App-API-Sensoren und OpenAPI-MQTT-Appliances aktualisiert** — behebt Thermometer und andere Sensoren, die auf offline hingen während Werte weiter aktualisiert wurden.

## Themen

- **[Einrichtung](Einrichtung)** — was dieser Adapter kann und was nicht, Kanäle, Credentials, wie du einen API-Key bekommst, Zwei-Faktor-Verifizierung
- **[Geräte](Geraete)** — alle unterstützten Modelle, Status-Bedeutung, wie du helfen kannst wenn dein Gerät auf ⚪ steht
- **[Datenpunkte](Datenpunkte)** — jeder Datenpunkt, wo er liegt, was er tut
- **[Sensoren und Appliances](Sensoren-und-Appliances)** — Thermometer, Heizgeräte, Wasserkocher, Eiswürfelbereiter, …: State-Tree, Update-Takt, Troubleshooting
- **Lights**
  - **[Segmente](Segmente)** — warum die Anzahl manchmal falsch ist, der Assistent, gekürzte Strips, Batch-Befehle
  - **[Szenen und Snapshots](Szenen-und-Snapshots)** — warum das Szenen-Dropdown leer sein kann, der Speed-Slider, die zwei Snapshot-Arten
  - **[Gruppen](Gruppen)** — wie Govee-Gruppen hier funktionieren, was du für volle Gruppensteuerung brauchst
- **[Verhalten](Verhalten)** — Ordnernamen, Startdauer, was tun wenn etwas nicht stimmt

Allgemeine Fragen im [ioBroker-Forum](https://forum.iobroker.net/), Bugs und Wünsche als [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues).
