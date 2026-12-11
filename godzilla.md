# TheGODZILLAnode

GODZILLA is the passive detection head: one source tree on three ESP32-S3 touch boards. It listens on its own 2.4 GHz radio, classifies what it hears, shows it on screen, and reports every contact to the hub. It transmits nothing but its own announcements and detection reports.

## 01 · The boards — One tree, three boards

Parts a board lacks are compiled out, never faked, so the screen never shows a reading the board can’t take.

| Board | Screen / touch | Extras | Build env | Bench |
| --- | --- | --- | --- | --- |
| 2.8″ ESP32-S3 Display (ES3C28P) | ILI9341V 240×320 / FT6336G | microSD; battery volts; no RTC → no Watch | `godzilla-es3c28p` | Verified |
| Waveshare ESP32-S3-Touch-LCD-1.85B | ST77916 360×360 round / CST816S | RTC, IMU, microSD | `godzilla` | Build only |
| Waveshare ESP32-S3-Touch-AMOLED-2.06 | CO5300 410×502 AMOLED / FT3168 | RTC, IMU, AXP2101 battery, microSD | `godzilla-amoled206` | Build only |

**Build only** = compiles in CI and its logic passes native tests, but no bench pass recorded yet. Sources: CHANGELOG "Verified" and [`godzilla_node/README.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/godzilla_node/README.md). Porting to a new board: [Adding a GODZILLA board](boards).

## 02 · Flashing — Per board

Pick your board in [the Dock](https://wilcox101-maker.github.io/poseidon_adv/flash/) (it marks the 1.85B and AMOLED-2.06 images not bench-verified), or build it:

```
pio run -e godzilla            # 1.85B (round)
pio run -e godzilla-amoled206  # AMOLED-2.06
pio run -e godzilla-es3c28p    # 2.8" ES3C28P (bench-verified)
```

On a Launcher-equipped ES3C28P, the app-only `godzilla-es3c28p-launcher` BIN installs from SD. Flash GODZILLA from the same build as the hub so both run wire v5. Build detail: [Build from source](build#godzilla).

## 03 · The screens — Swipe through the ring — each one in full

Touch-first: screens sit in a ring you swipe through, with a persistent top bar showing the screen name, page dots, the alert count and the link state. The screenshots are rendered from the node’s own LVGL UI at each board’s real resolution, with sample data — not device photos. The 2.8″ ES3C28P has no clock, so it has no Watch.

### 2.8″ ES3C28P (bench-verified)

![GODZILLA Signals screen](https://wilcox101-maker.github.io/poseidon_adv/screens/godzilla/es3c28p-signals.png)

Signals

![GODZILLA Hunt screen](https://wilcox101-maker.github.io/poseidon_adv/screens/godzilla/es3c28p-hunt.png)

Hunt

![GODZILLA Lab screen](https://wilcox101-maker.github.io/poseidon_adv/screens/godzilla/es3c28p-lab.png)

Lab

no watch

Watch

![GODZILLA Status screen](https://wilcox101-maker.github.io/poseidon_adv/screens/godzilla/es3c28p-status.png)

Status

### Signals

*Home*

The home screen. Every nearby contact, ranked by signal strength.

**Shows:** Each row is one device: name or address, type, a live RSSI bar and the family accent (red = surveillance or Remote ID, amber = tracker). Filter chips across the top narrow the list: All, BLE, Wi-Fi, AP, Alerts.

**How to drive it:** **Tap a row** to jump to Hunt on that contact. **Long-press a row** to pin it above the sort so it stays put as signals move. Tap a filter chip to switch the view.

**Reading it:** A strong, steady row near the top with a red accent is a surveillance-class device close by; a row that climbs as you walk is getting nearer.

### Hunt

*Follow one*

One contact’s live signal strength and whether it is getting stronger or weaker.

**Shows:** A large strength meter, a stronger/weaker trend arrow, and the last minute of readings as a sparkline. This is a proximity meter, not a direction finder — one omnidirectional antenna, so no bearing.

**How to drive it:** Reach it by tapping a row on Signals. The backlight stays on while the target is being heard. Swipe back to the ring to leave.

**Reading it:** Rising = closer, falling = further. Walk, watch the trend, and let it lead you — it cannot point a direction, only tell you warmer or colder.

### Lab

*Decode BLE*

The raw BLE advertising payload each nearby device announces, decoded on screen.

**Shows:** For each advertiser: the local name, the address type (public / random), the advertising flags and the decoded manufacturer or service bytes.

**How to drive it:** Swipe to it in the ring. It is read-only — nothing is transmitted.

**Reading it:** Lets you see why a device was classified as it was, straight from the bytes it broadcast.

### Watch

*Clock boards only*

A brass-and-ivory pocket watch face. Present only on boards with a real-time clock (1.85B and AMOLED-2.06).

**Shows:** The time from the board’s RTC, drawn as the Classic face, which reads the chosen case finish.

**How to drive it:** Swipe up from the ring to reach it on a clock board. Customise the case finish (and, where enabled, accent and background) in Settings — see below.

**Reading it:** The ES3C28P has no RTC, so it has no Watch and the row is compiled out, never faked.

### Status

*Health + Recon*

The node’s own vitals, and the control for the Recon log.

**Shows:** Publish counters (how many detections it has reported), uptime, and the board’s live touch, motion and battery lines — each present only if the board has that part.

**How to drive it:** **Long-press** the screen to start or stop a Recon log to microSD (section 07). Swipe to leave.

**Reading it:** A climbing publish counter with a healthy link means the node is seeing and reporting devices; a flat counter means it is hearing nothing new.

<details><summary>the same screens on the other two boards</summary><h3>Waveshare 1.85B (round)</h3><div class="gzgrid"><figure class="gzshot"><img alt="GODZILLA Signals screen" loading="lazy" src="../screens/godzilla/185b-signals.png"/><figcaption>Signals</figcaption></figure><figure class="gzshot"><img alt="GODZILLA Hunt screen" loading="lazy" src="../screens/godzilla/185b-hunt.png"/><figcaption>Hunt</figcaption></figure><figure class="gzshot"><img alt="GODZILLA Lab screen" loading="lazy" src="../screens/godzilla/185b-lab.png"/><figcaption>Lab</figcaption></figure><figure class="gzshot"><img alt="GODZILLA Watch screen" loading="lazy" src="../screens/godzilla/185b-watch.png"/><figcaption>Watch</figcaption></figure><figure class="gzshot"><img alt="GODZILLA Status screen" loading="lazy" src="../screens/godzilla/185b-status.png"/><figcaption>Status</figcaption></figure></div><h3>Waveshare AMOLED-2.06</h3><div class="gzgrid"><figure class="gzshot"><img alt="GODZILLA Signals screen" loading="lazy" src="../screens/godzilla/amoled206-signals.png"/><figcaption>Signals</figcaption></figure><figure class="gzshot"><img alt="GODZILLA Hunt screen" loading="lazy" src="../screens/godzilla/amoled206-hunt.png"/><figcaption>Hunt</figcaption></figure><figure class="gzshot"><img alt="GODZILLA Lab screen" loading="lazy" src="../screens/godzilla/amoled206-lab.png"/><figcaption>Lab</figcaption></figure><figure class="gzshot"><img alt="GODZILLA Watch screen" loading="lazy" src="../screens/godzilla/amoled206-watch.png"/><figcaption>Watch</figcaption></figure><figure class="gzshot"><img alt="GODZILLA Status screen" loading="lazy" src="../screens/godzilla/amoled206-status.png"/><figcaption>Status</figcaption></figure></div></details>

## 04 · Gestures — How to drive it

These are the lines of the node’s own first-run help card ([`godzilla_node/main/gz_help.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/godzilla_node/main/gz_help.h)), shown once per node at boot.

| Gesture | Does |
| --- | --- |
| Swipe left or right | Next or previous screen in the ring |
| Swipe down | Home (Signals) |
| Tap the top bar | Open the hub launcher: every screen, the alert log and settings |
| Long-press | The current screen’s action (pin a row on Signals, start/stop Recon on Status) |
| Swipe up | The Watch, on boards with a clock |

The screen dims after a minute idle and wakes on touch, or on motion on the boards with an IMU. During a Hunt the backlight stays up while the target is being heard, which matters as you walk.

## 05 · Settings and customiser — Alerts, always-on and the look

Tap the top bar to open the hub launcher, then the gear tile. The settings model is pure and native-tested ([`godzilla_node/main/gz_customiser.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/godzilla_node/main/gz_customiser.h), [`godzilla_node/main/gz_cust_rows.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/godzilla_node/main/gz_cust_rows.h)); the rows a board shows depend on what it has.

| Setting | What it does |
| --- | --- |
| **Alerts** | One switch per alerting family, so you can mute the ones you don’t care about. Rows: Flock, Raven, Remote ID, Skimmer, Camera, Smart glass, and Trackers (Find My / AirTag / Tile / SmartTag share one switch). Source: [`godzilla_node/main/gz_alerts_page.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/godzilla_node/main/gz_alerts_page.h). |
| **Always-on** | Keep the screen lit rather than dimming after a minute idle. Costs battery. |
| **Case finish** | The Watch face’s metal finish (clock boards). The Classic face reads this. |
| **Accent / Background / Face** | Nine accents and a background choice; the face picker is compiled in only behind `GZ_CUST_FACE_ROWS` (a face dispatcher that is not in the shipping build), so by default the watch is the Classic face. |
| **Complications** | Up to four watch complication slots, each choosing what that corner shows. |

**Settings survive a reflash**

Customiser and alert choices persist in the node’s NVS and are versioned, so a firmware update keeps them. The alert thresholds (e.g. a tracker must be seen several times before it alerts) are fixed in [`godzilla_node/main/gz_alert.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/godzilla_node/main/gz_alert.h).

## 06 · Detection families — What GODZILLA classifies

Each detection is tagged with a family by the shared classifiers. The on-wire values (append-only) are listed on the [protocol page](protocol#families); in plain terms:

- **Trackers** — AirTag, Find My, Tile, Samsung SmartTag (amber accent).
- **Surveillance** — Flock and Raven-style cameras/sensors, covert or IP cameras, ALPR, body-cams, recording smart glasses (red accent).
- **Drones** — Remote ID broadcasts (red accent).
- **Beacons and generic** — iBeacons, generic Wi-Fi APs and clients, generic BLE.
- **Skimmers** — Bluetooth card-skimmer signatures.

A priority alert opens an overlay with a **HUNT** button: one tap follows that device, a tap elsewhere dismisses it. Per-family alert switches live under the gear tile in the hub launcher, so you can mute families you don’t care about.

## 07 · The Recon log — Logging to microSD

On a board with a card slot, long-press the Status screen to start or stop a Recon session. Detections are written as CSV to `/recon/<year>/<MMDDHHMM>.CSV`: one row when a device is first seen, then at most every 30 seconds per device, to keep the file small. It never formats the card.

**Why strength, not direction**

GODZILLA has a single omnidirectional antenna, so it cannot measure bearing. Hunt shows whether a signal is getting stronger or weaker as you move, which is enough to walk something down, but the dot layout on screen is a stable hashed slot, not a real direction.

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 08 · Bench status — What’s proven on which board

| Board | State | Source |
| --- | --- | --- |
| 2.8″ ES3C28P | Bench-verified | CHANGELOG “Verified”, [`godzilla_node/README.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/godzilla_node/README.md) |
| Waveshare 1.85B (round) | Build only | Compiles + native tests pass; no bench pass logged |
| Waveshare AMOLED-2.06 | Build only | Compiles + native tests pass; no bench pass logged |

The detection logic, classifiers, batching and UI maths are shared and native-tested, so they behave the same on every board; what is not yet bench-proven on the two Waveshare boards is the display and touch bring-up. Live grading for the whole project: [Bench status](status).

Keep reading
