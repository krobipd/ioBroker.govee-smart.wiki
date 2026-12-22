**English** | [Deutsch](Einrichtung)

# Setup

## What this adapter does

Controls all **Govee WiFi products**:

- Lights — strips, bulbs, panels, curtain lights, …
- Sensors — Govee thermometers and hygrometers (e.g. H5179)
- Appliances — heaters, humidifiers, kettles, ice makers, fans, purifiers, …

The Wiki page **[Devices](Devices)** lists every model the adapter knows about and its test status (verified ✅, user-confirmed 🟢, untested ⚪).

## What it does not

- **Bluetooth-only Govee devices** — they don't speak WiFi. The adapter has no BLE stack and there is no plan to add one.
- Govee features that don't exist over WiFi (e.g. button shortcuts on a Govee remote)

## Channels

The adapter uses every channel Govee offers and picks the fastest available one for each device.

| Channel | Used for | Needs |
|---|---|---|
| **LAN** (UDP) | Lights with LAN mode enabled | nothing |
| **AWS IoT MQTT** | Real-time status push for lights | Govee email + password |
| **OpenAPI MQTT** | Push events for sensors and appliances (lack_water, ice_full, body_appeared, …) | API key |
| **Cloud REST v2** | Capabilities, scenes, control fallback for everything | API key |
| **App API** | Sensor readings (temperature/humidity) — Govee's official API returns empty for thermometers, the App API doesn't | Govee email + password |

Sensors and appliances always need at least the API key — they have no LAN protocol.

## Credential levels

| You give it | You get |
|---|---|
| nothing | Discovery, power, brightness, color, color temperature, local snapshots — for lights with LAN mode |
| + API key | + device names, scenes, segments, Cloud snapshots, **sensor and appliance support** |
| + email and password | + real-time status push for lights, **app groups** (they need both — see [Groups](Groups)), **app-api sensor readings** |

## Getting a Govee API key

1. Open the **Govee Home** app on your phone
2. Profile → Settings → About Us → **Apply for API Key**
3. Enter a reason, submit — the key arrives by email within a few minutes

The key is free, has no expiry, and is tied to your Govee account. Treat it like a password.

## Email and password

The adapter uses the same login as the Govee Home app. If you signed up with Google or Apple, set a password in the app first (Profile → Settings → Account → Password).

Important: signing in via **"Sign in with Apple"** or **"Sign in with Google"** does not count here — it only works inside the app; the adapter can only use the e-mail address + password combination. To verify your credentials, sign out of the Govee Home app and deliberately sign back in using the **e-mail address** and **password** fields — not one of the Apple/Google sign-in buttons.

If the adapter logs `Login failed: email not registered` although the app works, the app signs you in through Apple or Google — or the account's e-mail address was changed at some point. Either way: set a password for the current account e-mail (see above), sign in to the app with exactly that combination and check that your devices show up there — then enter the same combination in the adapter. App and adapter must run on the same account. Only once that is confirmed and a device is still missing from this very account, pairing it again is the last resort.

### Where you enter all of this: the connection card

Since v2.25.0 the adapter settings show one **Govee connection** card instead of a row of separate fields and buttons. It has three lines, each with a status dot (green = connected, grey = not set up):

| Line | What it is for |
|---|---|
| **LAN** | Always on, nothing to enter. Local control for lights. |
| **Cloud API key** | Optional. Adds device names, scenes, snapshots and segments. |
| **Real-time status** | Optional. Your Govee account email + password, then **Connect**. Enables live status push. |

**Connect** signs in right away with whatever you just typed — you don't have to save first. When it reports success, save the settings so the login is kept.

> The card needs **Admin 8**. Since v3.3.0 the adapter declares `admin >= 8.3.27`; on an older Admin the settings page cannot render it.

### Govee asks for a verification code

The first time a new client (this adapter, a particular install) tries to log in, Govee sends a 6-digit code by email and waits for it before issuing the MQTT credentials. This is **not** account-level 2FA — your account doesn't have to have 2FA enabled. It's a one-time check per client; once Govee has seen this adapter once, it stops asking.

You don't have to do anything to get there: as soon as Govee asks, the card opens a code area underneath the real-time line, with the hint that a code was mailed to you.

1. Take the 6-digit code from the email and type it into **Verification code**.
2. Press **Confirm code**. If the code arrived too late or was mistyped, **Request new code** fetches a fresh one.
3. Once Govee accepts, the card says so. Save the settings — the status dot turns green as soon as the adapter itself has reconnected with them.

If the background login needs a code again later while the settings are closed, you get a notification (the bell icon in the admin header) pointing you back to the card. The whole request-and-enter flow lives in the card only — there is no separate button elsewhere.

The MQTT credentials are saved (encrypted) across restarts, so this dance is one-off per client.

## How credentials are stored

Since v2.11.0 the adapter encrypts **API key, Govee password and the 6-digit verification code** at rest. js-controller does the encryption transparently — you enter the values in the adapter settings as usual, the on-disk representation is encrypted.

**One-time upgrade note:** If you came from an older version where these fields were stored in plain text, you may see garbled values in the adapter settings after upgrading to v2.11.0 — re-enter the API key and Govee password once in the adapter config, save, and you are done. New installs are unaffected.

The encrypted MQTT bundle, derived after the first successful login, is included in the encryption from day one — nothing to do there.

## Network interface

If you have multiple network interfaces (Wi-Fi *and* Ethernet, or multiple VLANs), the adapter may listen on the wrong one and not find devices. Pick the right interface in the adapter settings under **Network Interface**.

## Finding lights

The setting **Find lights** decides where the search goes (since 3.3.0):

- **Network search and entered addresses** (default) — the Govee multicast address, the broadcast address of the selected network interface's network (every card's network for "all interfaces"), every light the adapter has seen before, and the addresses you entered.
- **Only network search** — the same without the entered addresses.
- **Only entered addresses** — the adapter asks nothing but the addresses you entered.

With a Govee account (email and password) the network search also asks the address Govee's account knows for each light.

**Add a light by its IP address** under **Devices** when the search does not reach it — ioBroker in Docker without the host network, or the lights in a routed network such as a separate IoT VLAN. The adapter asks that address once; the light answers with its model and gets its card. On a light's card, **Edit IP address** changes the address, an empty field removes it. The light must have "LAN Control" switched on in the Govee app, and ports 4001–4003 must be open between ioBroker and the light. Without an entered address there are the two other ways: give ioBroker its own interface in that network, or let the router forward multicast and broadcast on ports 4001/4002 (multicast relay).

## Devices in the settings

Under **Devices** the settings show every device as a card: its model, address, reachability and the ways it runs over — LAN, Govee account, API.

**Delete** on a card removes the device with its datapoints. The adapter writes it to its list of excluded devices first: no device list of your Govee account and no answer to the network search brings it back. **Excluded devices…** lists them; tick one to admit it again — it returns with the next device list or its next answer to the search. A light also comes back when you add its address again.

When a device or a datapoint goes, a datapoint you record (History, InfluxDB, SQL) stays with everything above it, and the log counts it. **Delete datapoints with recording** lets it go as well; with **Delete the recorded data too** each recording instance deletes its data first.

## Ports

| Port | Protocol | Direction | Purpose |
|---|---|---|---|
| 4001 | UDP | Outbound (multicast 239.255.255.250) | LAN device discovery |
| 4002 | UDP | Inbound | LAN device responses |
| 4003 | UDP | Outbound | LAN device commands |

All ports are fixed by the Govee LAN protocol and cannot be changed. If your ioBroker server sits behind a firewall or in a separate VLAN, make sure UDP traffic on these ports can reach your Govee devices.

Since 2.37.0 the settings show the inbound port 4002 as a read-only field: the admin's port check warns you when another adapter on the same host already uses it, and a second instance of this adapter cannot share it.

**Port 4002 taken by another process.** Since 2.40.0 the adapter no longer shares port 4002 with another program (a second instance, homebridge-govee, govee2mqtt on the same host). Before, both got the port and only one of them received the lights' replies — silently. Now the local channel stops with a warning and a notice in the admin telling you to stop the other program; after that, restart this instance.

## Untested devices

Many Govee SKUs are listed in `devices.json` but no tester has confirmed them yet — they show ⚪ on the [Devices](Devices) page. They appear and work like any other device, and every correction the catalogue carries for a model (e.g. a color-temperature range) applies to exactly that model. At start the log names such a model "untested" and asks for a diagnostics report: open the **Expert** tab, create the report under **Diagnostics** and attach the file to a GitHub issue — with it the model moves up.
