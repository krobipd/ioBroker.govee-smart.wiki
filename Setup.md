**English** | [Deutsch](Einrichtung)

# Setup

## What this adapter does

Controls **Govee smart lights**:

- LED strips
- Bulbs
- Light panels

## What it does not

No heaters, humidifiers, fans, air purifiers, sensors, plugs, ice-makers, kettles or thermometers. For those try **[ioBroker.govee-appliances](https://github.com/krobipd/ioBroker.govee-appliances)** (different device classes can be split between both adapters, they're designed to coexist).

## LAN in the Govee Home app

The adapter finds lights via UDP multicast on your LAN. For that to work, each device needs LAN control enabled in the Govee Home app. Not every model supports it — check the [official device list](https://app-h5.govee.com/user-manual/wlan-guide).

## Credential levels

The adapter works at three levels. More credentials = more features, but the lower tiers already cover everyday use.

| You give it | You get |
|---|---|
| Nothing | Discovery, power, brightness, color, color temperature, local snapshots — all over LAN |
| + API Key | + Device names from the Cloud, scenes, segments, Cloud snapshots, basic groups |
| + Email and password | + Real-time status push (MQTT), full group control (scenes, music across members) |

## Getting a Govee API key

1. Open the **Govee Home** app on your phone
2. Profile → Settings → About Us → **Apply for API Key**
3. Enter a reason, submit — the key arrives by email within a few minutes

The key is free, has no expiry, and is tied to your Govee account. Treat it like a password.

## Email and password

The adapter uses the same login as the Govee Home app. If you signed up with Google or Apple, set a password in the app first (Profile → Settings → Account → Password).

## Running alongside govee-appliances

Both adapters share the same API key and the same daily budget on Govee's side. `govee-smart` detects when `govee-appliances` is running and automatically halves its rate limits so both stay under the daily quota. Nothing to configure.

## Network interface

If you have multiple network interfaces (Wi-Fi *and* Ethernet, or multiple VLANs), the adapter may listen on the wrong one and not find devices. Pick the right interface in the adapter settings under **Network Interface**.
