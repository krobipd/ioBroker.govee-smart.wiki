**English** | [Deutsch](Gruppen)

# Groups

> *This page is for **Govee lights**. Sensors and appliances are not group-able in the Govee app and have no group state tree.*

Groups are **Govee device groups** — the ones you create in the Govee Home app ("All Living Room Lights", etc.). Create and manage groups in the Govee Home app — the adapter mirrors them automatically under `govee-smart.0.groups/`.

## What you need for which level

| Feature | API key only | + Email and password |
|---|---|---|
| Group folder appears, name visible | ✓ | ✓ |
| Members listed in `info.members` | — | ✓ |
| Power / brightness / color fan-out | — | ✓ |
| Scenes / music fan-out | — | ✓ |

Without email and password, groups are effectively read-only shells. The reason: the member list needs a different API that requires account credentials.

## How fan-out works

When you write to a group's `control.power` or `scenes.light_scene`, the adapter does **not** send a single Cloud group command. Instead it loops through the members and sends individual LAN / ptReal commands to each device.

Consequences:

- Group commands are fast (LAN), but not perfectly simultaneous — members update within milliseconds of each other
- If one member is offline, the others still react
- The offline members are listed in `info.membersUnreachable` (comma-separated `sku_shortid`s). The state stays present with an **empty string** when everything is reachable — no datapoint flicker, no "has no existing object" WARN.

## Capability intersection

A group's capabilities are the **intersection** of its members. A scene that exists on device A but not on device B won't appear in the group's scene dropdown — because the group can't guarantee all members will react.

Workaround: control individual devices for scene-specific behavior.

## What groups don't have

- No model, serial, IP — they're virtual
- No segments, snapshots or diagnostics export
- No individual per-member status — check the member devices for that
