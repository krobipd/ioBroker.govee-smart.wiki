**English** | [Deutsch](Startseite)

# ioBroker.govee-smart Wiki

This wiki is written for **users of the adapter**, not developers. It explains the parts that aren't obvious from the state tree.

## What's new in v2.1.0 (2026-05-01)

- **2FA login flow** for Govee accounts that require email verification — see [Setup → Two-factor verification](Setup#two-factor-verification).
- **`info.diagnostics_tier` per device** (verified / reported / seed / unknown) — full layout on the [State tree](State-Tree) page.
- **`info.online` now updates for App-API sensors and OpenAPI-MQTT appliances** — fixes thermometers and other sensors stuck at offline while readings keep updating.

## Topics

- **[Setup](Setup)** — what this adapter does and doesn't cover, channels, credentials, how to get an API key, two-factor verification
- **[Devices](Devices)** — every supported model, status meanings, how to help when your device shows ⚪
- **[State tree](State-Tree)** — every datapoint, where it lands, what it does
- **[Sensors and Appliances](Sensors-and-Appliances)** — thermometers, heaters, kettles, ice makers, …: state tree, update cadence, troubleshooting
- **Lights**
  - **[Segments](Segments)** — why the count is sometimes wrong, the wizard, cut strips, batch commands
  - **[Scenes and Snapshots](Scenes-and-Snapshots)** — why the scene dropdown can be empty, the speed slider, the two snapshot types
  - **[Groups](Groups)** — how Govee groups work here, what you need for full group control
- **[Behavior](Behavior)** — folder naming, startup time, what to do if something looks wrong

General questions on the [ioBroker Forum](https://forum.iobroker.net/), bug reports and feature requests as a [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues).
