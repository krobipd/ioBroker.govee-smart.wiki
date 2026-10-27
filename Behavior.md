**English** | [Deutsch](Verhalten)

# Behavior

## Folder naming

Device folders use **`sku-shortid`** — for example `h61be-1d6f`. Two devices of one model that end in the same four characters get a folder each — the second one carries its whole device id. The human-readable name from the Govee Home app is stored in `common.name` and in `info.name`, but the folder id stays stable.

**Why:** Names in the Govee Home app can change. If the folder id changed with them, all your scripts and visualisations would break on every rename. The `sku-shortid` is rock-solid.

**How to navigate:** in ioBroker Objects, the human name is shown next to the folder — you don't have to memorise the id.

## Startup duration

First start after fresh install takes up to about a minute. The adapter is:

1. Scanning the LAN for devices
2. Authenticating with MQTT (if email+password given)
3. Pulling the device list and scene libraries from the Cloud (if API key given)

Restarts after that are fast because everything is cached locally.

## What the startup log shows

When the adapter finishes its first round of discovery + login + Cloud refresh, the ready log line lists the configured channels with their status:

```
LAN ✓  Cloud REST ✓  Lights Push ✓  Sensor Push ✓
```

Channels that aren't configured (no API key, no account login) are simply omitted — no `Cloud REST ✗` for someone running LAN-only on purpose. Network or Cloud failures show up as readable messages ("timeout reaching Govee Cloud after 5 s", "rate-limited by Govee — will retry") instead of raw Node.js errors.

## Why some actions feel fast, others slow

- **LAN commands** (power, brightness, color, local snapshot restore, segments): effectively instant
- **Scenes, music, Cloud snapshots**: activated locally over LAN, almost as fast
- **Cloud fallback** (only used when LAN fails): noticeably slower and rate-limited — see [Cloud vs LAN](#cloud-vs-lan--why-speed-matters) below for the numbers

The adapter always picks the fastest available channel. If a command takes a moment, it usually means LAN was unreachable and Cloud kicked in.

### Activating a scene while the device is off

Selecting a scene from the dropdown turns the LEDs on and starts the effect immediately. The `control.power` state can lag behind by a couple of seconds though — the device pushes its new power state via MQTT after the scene runs, not before. So the LEDs are already alive when the dropdown returned, but `control.power = true` may flip slightly later. Not a bug — that's the order Govee sends the events in.

## Status updates

For **lights:**
- **With email and password:** real-time push via AWS IoT MQTT, instant reflection in ioBroker
- **Without MQTT:** you only see the values the adapter *writes* — if you change something via the Govee app or a physical remote, ioBroker won't notice until the next LAN poll

For **sensors and appliances** (no LAN protocol):
- **App API poll** runs every 2 minutes for thermometer-style readings (temperature, humidity, battery)
- **OpenAPI MQTT** delivers events (lack_water, ice_full, body_appeared, …) instantly when the adapter is connected — see `info.openapiMqttConnected`

### When `info.online` flips

Since v2.29.0 there is **one rule for every kind of device**, applied in this order.

**A light with the local API enabled** — the LAN reply decides, with a **90-second freshness
window**: every LAN discovery or status reply resets the timer; 90 s without one and `info.online`
goes to `false`. Cloud and push do NOT mark such a light online, even when they are active — earlier
versions let them, and that produced false `online = true` during real outages.

That rule survives a restart. The adapter remembers for a week that a device once answered locally,
so a light is never judged by the (slower, cached) cloud picture just because the first LAN scan of a
fresh start has not run yet. If you switch the local API off in the Govee app, the device moves to
the cloud path after that week instead of staying grey forever.

**A device behind a Govee gateway** — battery sensors and buttons. They have no connection of their
own: they wake, send over the radio link and sleep again. **Their gateway decides whether they can be
reachable at all.** A dead gateway means unreachable; a live gateway on its own is not enough,
because a flat battery or a device out of range stays silent while the gateway keeps reporting. The
positive evidence stays the device's own fresh reading.

**A device Govee itself reports on** — sensors, appliances, and lights without a local API. Govee's
word decides, in both directions; an explicit "offline" from Govee wins even while the cloud is up.
**That word expires after 30 minutes.** Otherwise a device that reported once in December would
still read as reachable in November while it sits in a drawer. Three sources renew it: the account
push, the 2-minute account list — which since v2.30.0 also runs for installations whose only cloud
devices are lights — and, for a light without a local API on an installation that has only an API
key (no account login), a query of Govee's device state every 20 minutes (since v2.32.0; it received
an answer for the first time in v2.35.0). Appliances and sensors are never part of that query — see
the v2.35.0 note below. Since v2.33.0 the device's own status push outranks that list for 30
minutes: when a light has just reported its state itself, a list that still calls it offline does
not turn it grey — Govee's list flag is known to lag behind the device.

**Nothing ever reported on the device** — then it counts as not reachable. That is the honest
answer when there is no evidence, and it is what an unplugged device deserves.

> **New in v2.39.0 — the adapter asks the device itself.** Govee's account list said "offline" for
> every Wi-Fi light and appliance in every diagnostics report ever attached to an issue (81 of 81
> polls), while the devices executed commands — a purifier or a bulb without a local API therefore
> showed as unreachable except for the half hour after a switch, or after the Govee app had nudged
> it (#47). Since v2.39.0 the adapter does what the app does when it opens: over the account
> connection it asks a device whose own voice has been quiet for ten minutes for its status. A device
> that is there answers within a second — that answer is its own push and keeps it reachable; a
> device that is unplugged stays silent and turns grey after the 30 minutes. Needs the Govee account
> (email + password); nothing to configure.

> **Fixed in v2.35.2.** Govee's answer to the device-state query for a device it cannot reach
> carries the values of the *last contact* together with an explicit "offline" — an unplugged light
> came back as "switched on, brightness 100". Since v2.35.2 only the reachability of such an answer
> is applied; the values stay what the adapter last learned from the device itself. And since
> v2.35.1 the start-up query no longer waits behind the loading of the scene libraries — with a
> dozen lights it arrived seven minutes after the start.

> **Fixed in v2.35.0.** Govee's device-state query — the source of an appliance's filter life,
> air quality, mode and level, and of a cloud-only light's state at start — was read from the
> wrong field of Govee's answer since the adapter's first version and never delivered a value
> (#47). Two consequences for reachability: a light without a local API on an installation with
> only an API key is now really renewed by the 20-minute check described above, and appliances are
> no longer part of that check at all — it would spend 72 of the 90 cloud calls Govee allows an
> appliance per day, and those calls are for your commands. An appliance's `info.online` therefore
> comes from Govee's account list, from the device's own status push (30 minutes, see v2.33.0) and
> from the query at start.

> **Fixed in v2.33.0.** Lights without a local API (reported for the H600D GU10 bulbs, #46) flipped
> to unreachable a couple of minutes after the Govee app had shown them alive: the bulb pushed its
> state itself, and Govee's device list still said offline. The list is refreshed every two minutes
> and its flag lags behind the device; the bulb's own packet now counts for half an hour.

> **Fixed in v2.30.0.** Devices with no local API were shown as unreachable while they controlled
> perfectly — reported in issues #22, #25 and #26 for five lights, and in #31 and #18 for sensors
> behind a gateway, whose temperature and battery kept arriving all along.
>
> The cause: Govee announces reachability in its own packet kind on the account push, and the adapter
> dropped that packet's type before anything could read it. For appliances it was worse than missing —
> only the *arrival* of a packet counted, never its content, so Govee's own "this device is gone"
> message was taken as a sign of life.

> **Fixed in v2.29.1.** A light with no local API used to show as *not* reachable even while it
> controlled fine, because the adapter discarded the very information that would have said otherwise:
> Govee's state read carries the device's reachability, and nothing looked at it. It does now.
>
> v2.29.0 had tried to close the same gap by inferring reachability from the cloud CONNECTION instead
> — "the cloud answers and the account lists this device". That is a statement about the account, not
> the device: two unplugged strips were reported as reachable. A wrong green is worse than a wrong
> grey, because nobody notices it. That inference is gone.

Practical consequences:
- Power-off via remote / app: ~90 s until `info.online` reports `false` (the device stops answering LAN). The LED state itself (`control.power`) flips instantly via MQTT.
- Recovery after Wi-Fi blip: `info.online` flips back to `true` within ~1 s of the first fresh LAN reply.
- A device with no local API is reported unreachable once Govee says so and the device itself has been silent for 30 minutes, or once 30 minutes pass without any word about it — not because the cloud connection itself went down.

### What happens when the adapter is stopped

Stopping or restarting the instance sets every device to `info.online = false`, clears the group marker and puts `info.devicesOnline` to `0` — so the object tree shows what is true: nothing is being read right now. The same stamp runs again at the next start, **before** the first scan, and that is the part that matters after a crash or a power cut: a device that was online when the power went out no longer stays green forever. As soon as the first LAN replies come in, the reachable devices go back to green on their own.

*Fixed in v2.27.0.* Earlier versions only reset `info.connection` on shutdown; the device markers kept their last value, so every device stayed green while the adapter was off.

## Cloud vs LAN — why speed matters

| | LAN (UDP) | Cloud REST |
|---|---|---|
| Latency per command | ~50 ms | 5–10 seconds |
| Rate limit | none | per device: 30 state/scene reads a minute, 2 commands a second (bursts of 6); per account: 30 device-list calls a minute, 12 commands a second (bursts of 80) — Govee's v2 numbers, the adapter stays below them |
| Daily limit | none | none documented for the v2 API — the adapter keeps a safety counter |
| Status feedback | instant (MQTT push) | fire-and-forget |

The adapter picks LAN whenever available. Cloud REST is the fallback when a device has no local API enabled or when a specific command (like gradient toggle) only exists in the Cloud.

If you notice commands taking several seconds, check the adapter log for "LAN ✗" — it means your lights are running on Cloud-only mode. Enable the local API in the Govee Home app to get sub-50 ms response times: see [LAN ✗ troubleshooting](#lan-%E2%9C%97--lights-not-reachable-on-local-network) below.

## Govee Cloud — limits we cannot work around

The adapter pulls snapshots, scenes, device capabilities and sensor readings from Govee's servers and reacts to status pushes over AWS IoT MQTT. Govee's cloud infrastructure has a few quirks worth knowing about:

### Delay for new data

A change made in the Govee Home app (new snapshot, renamed scene, new capability after a firmware update) is sometimes visible through the API immediately, sometimes only after a few seconds to a few minutes. If something you expect doesn't show up: wait briefly and trigger a refresh (write `true` to `devices.<sku-shortid>.snapshots.refresh_cloud`). Once Govee delivers the data, the adapter picks it up automatically.

### No reverse channel for app and remote actions

When you activate a scene in the Govee Home app, restore a snapshot, switch on a music mode or pick a DIY scene, that command goes straight from your phone to the device — Govee does NOT send a notice "scene XYZ is now active" back to the cloud API or via MQTT. The adapter only sees the consequences (brightness, color, power, segment data change via MQTT push), but NOT which scene or snapshot should now show as "active" in ioBroker.

Concretely:

- **`control.power`, `control.brightness`, `control.color_rgb` and segment states are correct** — they come via MQTT.
- **`scenes.light_scene`, `scenes.diy_scene`, `snapshots.snapshot_cloud`, `music.music_mode` show the last value ioBroker itself set** — they do not reflect app or remote selections.

### Rate limit

Govee caps API calls per device and per account (see the table above). With several rapid actions on one device in a row the adapter spaces them out by itself — since v2.39.0 one device's queue never holds another device's commands back, and library downloads never stand in front of a command (until v2.38.3 one global window of 8 calls a minute covered everything, which is why the second half of a group switch used to wait a minute). If Govee still answers with a rate limit, the log shows `rate-limited by Govee` and the adapter continues on its own.

### A command Govee refuses because the device is offline

A cloud-only device sometimes drops off Govee's servers for a minute or two while it is still powered. Govee then refuses a command with "Device is offline", and the datapoint is **not** confirmed — it keeps the old value, the log says why. Since v2.39.0 the adapter keeps that command for five minutes and delivers it once the device reports back (its own status push, or a cloud answer that says online) — the newest write for a datapoint wins, a delivery Govee refuses again waits for the next sign of life. A power command the device already carries out by then is confirmed without being sent again.

## When something looks wrong

### Something unexpected is happening

Open the adapter's **Expert** tab, press **Diagnostics**, pick the device and press the button. The adapter builds a report — capabilities, current state, recent log lines, MQTT packets, the last few Cloud / App-API responses per endpoint (success + failure) — and your browser saves it as a file.

Open a [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues), attach the file, describe the problem. That usually solves it. The report is pseudonymised and far too long to paste, which is why it is a file.

What the file contains: the device's model, its Govee device id, its LAN address, the name you gave it in the Govee Home app, recent adapter log lines and the last API responses for that device. Credentials, tokens and gateway secrets are masked before the report is written; addresses, mail addresses and device names are replaced by stable markers (`name-1`, `address-1`, `mac-1`, …) that hold only inside one file.

### Common quick checks

| Symptom | First thing to check |
|---|---|
| No devices found | LAN enabled in the Govee Home app, correct network interface in adapter settings |
| Scenes dropdown empty | API key entered, adapter restarted once after entering it |
| Segment colors don't change | API key present, device shows `info.online = true`, device supports segments |
| Group folder missing, or the group does not react | API key AND email and password set — a group needs both (see [Groups](Groups)) |
| Status doesn't update | Email and password set for MQTT, or accept that without MQTT only adapter-initiated changes are reflected |

### Account, API key or password needs your attention

Some problems can only be fixed by you — a retry will not help. When the adapter hits one of these, it says so **once**: a single clear log line plus an ioBroker notification (the bell icon in the admin header), instead of repeating the same error every few seconds.

| Notification | What it means | What to do |
|---|---|---|
| Account verification pending | Govee asks for a verification code (sent by e-mail) before the app login works | Open the adapter settings — the connection card has the code field ready (see [Setup](Setup)) |
| Cloud API key rejected | the API key is wrong or expired | Generate a fresh key in the Govee Home app and paste it into the adapter settings |
| Govee password rejected | the e-mail/password login failed | Check the password in the adapter settings |

Once you fix the setting and the adapter reconnects, the notification resolves on its own. Transient problems (a timeout, a rate-limit, a Wi-Fi blip) are **not** raised this way — they retry quietly in the background.

### LAN ✗ — lights not reachable on local network

If the adapter log shows **LAN ✗** at startup, none of your lights responded to the LAN discovery scan. The adapter falls back to Cloud control, which works but is **~100× slower** (5–10 s per command vs ~50 ms on LAN) and rate-limited by Govee (2 commands a second per device).

**How to fix — enable the local API in the Govee Home app:**

1. Open the **Govee Home** app on your phone
2. Tap the device → gear icon (top right) → scroll down
3. Enable **LAN Control** (sometimes called "Local API")
4. Restart the adapter — the device should appear on LAN within 30 seconds

Not every Govee model supports the local API. See Govee's [LAN-supported device list](https://app-h5.govee.com/user-manual/wlan-guide) for supported models.

If the device IS in the supported list but still shows no LAN: make sure your ioBroker server and the Govee device are on the **same network/subnet** and that UDP multicast traffic (port 4001/4002/4003) is not blocked by your router or firewall. For lights in a routed network see [Setup](Setup#lights-in-another-subnet).

### Cloud rate-limit ("rate-limited by Govee")

Govee limits the Cloud API per device and per account (v2: 30 state/scene reads a minute and 2 commands a second per device, 30 device-list calls a minute and 12 commands a second per account; the v2 documentation names no daily limit, the adapter keeps a safety counter of 9 000 calls a day and 90 per appliance; a call that never reached Govee — the name did not resolve, the connection was refused — does not count). A 429 answer ("too many requests") is no outage — Govee answered. If the Cloud is not connected at start-up because of it, the ready-summary names the reason (`rate-limited by Govee — will retry`). If the adapter trips its own daily counter, it skips further Cloud calls until the daily reset (UTC midnight): a command over the Cloud then fails with "Daily Govee Cloud budget is used up" and stays unconfirmed, LAN keeps working. `info.cloudConnected` stays as it is, because Govee itself is reachable.

Writing `true` to `devices.<sku-shortid>.snapshots.refresh_cloud` repeatedly is the most common trigger — that re-pulls the device list and a couple of libraries, ~5–7 Cloud calls per click. Since v2.7.0 the refresh button lives *per device* (under each `snapshots/` channel) — there is no global `info.refresh_cloud_data` anymore. Hold off until the next day if the day-limit hit.

### Govee Cloud not reachable

If the adapter cannot reach the Govee server (no answer, no internet, DNS, firewall, certificate, or a 5xx server error), one failed call does not count yet — Govee drops single calls now and then. When a second call fails at least a minute after the first, with none getting through in between, the Cloud counts as down: `info.cloudConnected` and `groups.info.online` turn `false`, the log says once "Govee Cloud not reachable since …", and lights without LAN no longer keep `info.connection` green. The first accepted answer turns everything back to `true` ("Govee Cloud reachable again"). A command that never reached Govee (the name did not resolve, the connection was refused) is sent again after 1 and 2 seconds, within 10 seconds of the first attempt — Govee never received it, so it cannot switch twice. If it still fails, it stays unconfirmed — the value shows red in the object tree, the way ioBroker shows a command without feedback — and the log names the cause in words, e.g. `openapi.api.govee.com could not be resolved — DNS problem on this host? (tried 3 times)`. The adapter then asks the device for its real state once: with a Govee account on the next 2-minute tick over the account connection, with only an API key through one Cloud state read; the confirmed value replaces the red one. The adapter deletes nothing; it notices an outage only through calls that run anyway (switching, scenes, the regular check of lights without LAN).

### App version

The adapter's undocumented App-API endpoints (scene/music/DIY libraries) need a current Govee app version in their headers — Govee occasionally rolls out a new app and starts rejecting older headers a few weeks later. The adapter looks the current version up in the iOS App Store at start and once a day and uses it right away; the version bundled with the adapter is only the fallback while the lookup has not answered. There is nothing to configure and no datapoint for it — a failed lookup is a debug-level log line, and the adapter keeps the last version it knew.

### Wrong color temperature range or broken metadata

Some device models return wrong metadata via the Cloud. The adapter has built-in corrections for known cases. The Wiki page **[Devices](Devices)** lists every SKU and what corrections (if any) are applied. Each device's `info.tier` state shows where it sits in that catalogue (`verified` / `reported` / `seed` / `unknown`) — see [State tree](State-Tree) for the full breakdown.

If your device shows the wrong color-temperature slider range, behaves oddly, or your model isn't in the list at all: take a report from the **Expert** tab and attach it to a [GitHub Issue](https://github.com/krobipd/ioBroker.govee-smart/issues), and the next release can include a fix.
