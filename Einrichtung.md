[English](Setup) | **Deutsch**

# Einrichtung

## Was der Adapter kann

Steuert **Govee Smart Lights**:

- LED-Strips
- Glühbirnen
- Leuchtpanels

## Was er nicht kann

Keine Heizer, Luftbefeuchter, Ventilatoren, Luftreiniger, Sensoren, Steckdosen, Eiswürfelmaschinen, Wasserkocher oder Thermometer. Für diese Geräte gibt es einen eigenen Adapter in früher Entwicklung: **[ioBroker.govee-appliances](https://github.com/krobipd/ioBroker.govee-appliances)** — aktuell nur direkt von GitHub installierbar, noch nicht im ioBroker-Repository.

## LAN in der Govee-App aktivieren

Der Adapter findet Lampen per UDP-Multicast im LAN. Damit das funktioniert, muss in der **Govee Home App** pro Gerät LAN-Steuerung aktiviert werden. Nicht jedes Modell unterstützt das — in der [offiziellen Geräteliste](https://app-h5.govee.com/user-manual/wlan-guide) nachschauen.

## Stufen

Der Adapter funktioniert in drei Stufen. Mehr Zugangsdaten = mehr Funktionen. Die untere Stufe deckt den Alltag schon ab.

| Was du eingibst | Was du bekommst |
|---|---|
| Nichts | Geräte finden, Power, Helligkeit, Farbe, Farbtemperatur, lokale Snapshots — alles per LAN |
| + API-Key | + Gerätenamen aus der Cloud, Szenen, Segmente, Cloud-Snapshots, Gruppen-Basis |
| + E-Mail und Passwort | + Echtzeit-Status per MQTT, vollständige Gruppensteuerung (Szenen, Musik über Mitglieder) |

## Govee API-Key holen

1. **Govee Home App** auf dem Handy öffnen
2. Profil → Einstellungen → Über uns → **API-Key beantragen**
3. Grund eintragen, absenden — der Key kommt innerhalb weniger Minuten per E-Mail

Der Key ist kostenlos, läuft nicht ab und hängt an deinem Govee-Konto. Behandle ihn wie ein Passwort.

## E-Mail und Passwort

Der Adapter nutzt den gleichen Login wie die Govee-App. Bei Anmeldung über Google oder Apple vorher in der App ein Passwort setzen (Profil → Einstellungen → Konto → Passwort).

## Netzwerk-Interface

Wenn du mehrere Netzwerk-Interfaces hast (WLAN *und* Ethernet, oder mehrere VLANs), lauscht der Adapter eventuell auf dem falschen und findet keine Geräte. In den Adapter-Einstellungen unter **Netzwerk-Interface** das richtige auswählen.
