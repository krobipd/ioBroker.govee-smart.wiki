[English](Groups) | **Deutsch**

# Gruppen

> *Diese Seite ist für **Govee Lights**. Sensoren und Appliances sind in der Govee-App nicht gruppierbar und haben keinen Gruppen-State-Tree.*

Gruppen sind **Govee-Gerätegruppen** — die du in der Govee Home App erstellst ("Alle Wohnzimmer-Lampen" usw.). Gruppen in der Govee Home App anlegen und verwalten — der Adapter spiegelt sie automatisch unter `govee-smart.0.groups/`.

## Was du für welche Stufe brauchst

| Funktion | Nur API-Key | API-Key + E-Mail und Passwort |
|---|---|---|
| Gruppenordner erscheint, Name sichtbar | — | ✓ |
| Mitglieder in `info.members` gelistet | — | ✓ |
| Power / Helligkeit / Farbe an alle | — | ✓ |
| Szenen / Musik an alle | — | ✓ |

Eine Gruppe braucht beides: der API-Key listet sie, die Mitgliederliste kommt aus einer anderen API, die den Konto-Login braucht. Ohne Mitglieder wäre die Gruppe eine leere Hülle, deshalb legt der Adapter ihren Ordner seit 2.32.0 erst an, wenn die Mitglieder bekannt sind. Gesucht werden sie beim Start, nach einem manuellen Sync und mit jedem frischen Konto-Token, solange noch keine Gruppenliste geantwortet hat.

## Wie das Fan-Out funktioniert

Wenn du an `control.power` oder `scenes.light_scene` einer Gruppe schreibst, schickt der Adapter **keinen** Cloud-Gruppenbefehl. Stattdessen geht er die Mitglieder durch und schickt pro Gerät einen einzelnen LAN/ptReal-Befehl.

Konsequenzen:

- Gruppenbefehle sind schnell (LAN), aber nicht exakt zeitgleich — Mitglieder reagieren im Millisekundenabstand
- Fällt ein Mitglied aus, reagieren die anderen trotzdem
- Nicht erreichbare Mitglieder stehen in `info.membersUnreachable` (komma-separierte `sku-shortid`s). Wenn alles erreichbar ist bleibt der State mit **leerem String** stehen — kein Datenpunkt-Flackern, kein „has no existing object"-WARN.
- Das eigene `info.online` der Gruppe ist `true`, solange jedes Mitglied erreichbar ist, und wird `false`, sobald eines davon es nicht ist.

## Capability-Schnittmenge

Die Fähigkeiten einer Gruppe sind die **Schnittmenge** ihrer Mitglieder. Eine Szene die nur auf Gerät A existiert aber nicht auf Gerät B, taucht im Gruppen-Dropdown nicht auf — die Gruppe kann nicht garantieren dass alle Mitglieder reagieren.

Workaround: für szenenspezifisches Verhalten die Geräte einzeln steuern.

Die **Musik-Modi** der Gruppe folgen seit 2.40.0 derselben Regel: das Dropdown bietet die Modi, die jedes musikfähige Mitglied selbst meldet, und jedes Mitglied spielt den Modus dieses Namens aus seiner eigenen Liste („Piano Keys“ und „PianoKeys“ gelten als derselbe). Vorher bot die Gruppe die App-Bibliothek an, und ein Mitglied spielte, was an derselben Stelle seiner Liste stand. Ein Mitglied ohne Musik zählt nicht als erreicht.

## Was Gruppen nicht haben

- Kein Modell, keine Serial, keine IP — sie sind virtuell
- Keine Segmente, Snapshots oder Diagnostics-Export
- Keinen individuellen Mitglieder-Status — dafür das jeweilige Gerät anschauen
