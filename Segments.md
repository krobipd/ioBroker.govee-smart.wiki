**English** | [Deutsch](Segmente)

# Segments

> *This page is for **Govee lights** with segment support (LED strips, panels, glide lights). Sensors and appliances see [Sensors and Appliances](Sensors-and-Appliances).*

LED strips are split into **segments** — individually addressable color zones. A 3 m strip might have 15 of them; longer strips have more.

## What you need

- An **API key** — segment definitions come from the Govee Cloud
- The device must be reachable on **LAN** (check `info.online`)
- Setting segment colors while the strip is in Scene, Gradient or Music mode works — the adapter switches to color mode first, with no perceptible delay

One exception is the H60A6 ceiling light: it takes segments over the **Govee account** only, not over LAN. Segments 0 to 11 are its ring, segment 12 is the main light. The wizard is not offered for it.

## Why the count is sometimes wrong

Govee Cloud often reports incorrect numbers:

- **Under-reported:** Cloud says 15, your strip physically has 20 (common for long strips)
- **Self-contradicting:** Cloud returns 10 for brightness *and* 15 for color in the same response (e.g., H70D1 Icicle)

The adapter handles both:

- Starts with the smaller value (conservative default)
- Learns the real count from MQTT pushes and **corrects upward** as soon as the device reveals the truth
- Persists the learned count — survives restarts

In most cases you don't have to do anything. Set any segment to any color once; the real count arrives shortly after via MQTT.

## The Segment Detection Wizard

If you want to measure *right now*, or if you have a **cut strip with gaps**, use the wizard.

**Where:** Adapter settings → tab **Expert** → button **Segment detection**.

**How:**

1. Pick the LED strip from the dropdown (only online devices are listed)
2. Click **Start measuring** — the first segment flashes bright white, the rest go dark
3. Look at the strip:
   - Lights up where it should? → **Lit**
   - Dark at this position? → **Dark (gap)**
   - Strip ends here, nothing lights up anymore? → **Finished — end of strip**
4. Repeat per segment. The wizard measures the real length and spots gaps automatically.
5. **Review:** the measured map is shown as a grid. Click a cell to flip lit / gap if an answer was wrong, then **Apply** — or **Measure again**.
6. Done — the segment count and gaps are written to the state tree and persisted.

Leaving the card while a measurement runs (switching the tab, closing the settings) cancels it and restores the strip.

The running session's question ("Segment 7 — visible? / dark? / end of strip?") is shown in the wizard card itself; there is no datapoint for it.

The session aborts itself after 5 minutes of inactivity and restores the previous colors.

## Cut strips (manual mode)

Physically cut or broken segments need a **manual list** of the indices that actually exist. The wizard writes this when you answer "No" somewhere in the middle:

- `segments.manual_mode` = `true`
- `segments.manual_list` = e.g., `"0-8,10-14"` (segment 9 is cut)

You can also set these states by hand without the wizard. Formats for `manual_list`:

| Value | Meaning |
|---|---|
| `0-9` | Segments 0 through 9 |
| `0-8,10-14` | Segments 0-8 and 10-14, skip 9 |
| `0,1,2,3,4` | Same as `0-4` |

Set `manual_mode` back to `false` and the strip is treated as contiguous again.

## Batch commands

Setting 20 segments one by one means 20 state writes. Instead, write one string to `segments.command`:

**Format:** `segments:color:brightness`

| Command | Effect |
|---|---|
| `all:#ff0000:50` | All segments red, 50% brightness |
| `1-5:#00ff00` | Segments 1-5 green, brightness unchanged |
| `0,3,7:#0000ff:80` | Segments 0, 3 and 7 blue, 80% |
| `all::30` | Brightness to 30%, color unchanged (mind the `::`) |
| `2-4:ff8800` | `#` is optional |

Indices start at 0. Indices beyond the real count are skipped; a command without a single valid index is refused (not acknowledged). At least color *or* brightness must be given.
