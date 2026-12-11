# TheCardputer ADVhub

The hub you hold: an ESP32-S3 keyboard handheld that runs the whole Poseidon menu and drives the TRIDENT and GODZILLA nodes over ESP-NOW.

## 01 · Specs — The board

| Part | Detail |
| --- | --- |
| Module | Stamp-S3A, ESP32-S3FN8: 8 MB flash, 512 KB SRAM, **no PSRAM** |
| Screen | 240×135, keyboard-first "Deepwater" UI |
| Own radios | 2.4 GHz Wi-Fi, BLE, IR |
| Expansion | One radio hat at a time (Hydra RF or LoRa); microSD; USB-C |
| Firmware | Arduino on PlatformIO, in [`src/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/src) |

### Why no PSRAM matters

The Cardputer ADV module has no PSRAM, so Poseidon never allocates a full-screen frame buffer and uses fixed or pooled draw state throughout. A board profile that switches PSRAM on will report a PSRAM init failure and `getPsramFound()` returns false — expected here, not a fault. The app also sits at roughly 85% of its flash slot and shares the single 512 KB SRAM pool with the Wi-Fi and BLE stacks and the display, which is why features prefer fixed buffers over the heap and keep large assets on the SD card. Watch **System → Heap**.

## 02 · Radio hats — Sub-GHz, nRF24 and LoRa

| Cap | Adds | Wiring note |
| --- | --- | --- |
| Hydra RF cap (PINGEQUA) | Sub-GHz (CC1101) and 2.4 GHz (nRF24) | Uses the same physical wiring as Bruce's Hydra hat, so a hat set up for Bruce works here unchanged. |
| LoRa cap (CAP-LoRa1262) | LoRa (SX1262) and GNSS | Shares the SPI bus with the microSD. |

**One cap at a time**

Do not seat Hydra and LoRa together: both share the SPI bus with the microSD. Before a Hydra radio takes the bus, Poseidon holds the microSD and nRF24 chip-selects high (`cc1101_park_others()`) and restarts the GPS poller afterwards. The keyboard sits on I²C (TCA8418), which frees GPIO 3–7 and 13/15 for a hat. Full pin maps and GPIO sharing: [Hardware](https://wilcox101-maker.github.io/poseidon_adv/hardware.html).

## 03 · The Deepwater UI — Keyboard-first, 240×135

Everything is driven from the keyboard. A short boot reveal (any key skips it) leads to the main menu; nav keys are the arrows printed on `;` `.` `,` `/`, `Enter` opens, `` ` `` goes back, `?` shows help, and letter keys jump by mnemonic. Full keys and a worked example are on [Getting started](start); every menu item is in the [menu reference](menu).

### Themes

Eleven palettes under **System → Theme**, live-previewed: POSEIDON (default navy/ice/cyan), MATRIX, E-INK, SYNTHWAVE, PHANTOM, BLOOD, AMBER CRT, NIGHT CITY, SOLARIS, NORDIC FROST, GHOST PURPLE.

### Screensavers

A pool of theme-tinting idle screensavers (WARDRIVE cinema, MATRIX rain, RF waterfall, starfield warp, hex cascade, SAT skyplot and more) under **System → Saver Pick**, with a 2-minute idle takeover toggle and a shuffle option.

### Display options

**System → Display**: `M` motion, `B` large text, `A` ambient decoration; a Terminal / Carousel layout toggle. Reduced motion pauses decoration but never live measurements.

**No arming step**

Poseidon is operated as professional RF gear: there is no SAFE/ARMED step in front of a transmit (the interlock was removed in v0.9.3). The authorized-use rule is what binds every transmission — see [Safety and legal use](safety).

## 04 · Flashing the hub — Three ways

- **The Dock** (browser): [the Dock](https://wilcox101-maker.github.io/poseidon_adv/flash/) in Chrome or Edge flashes the newest green `master` build, SHA-256 checked. A dev build, not a release.
- **Factory image**: `poseidon-factory.bin` at `0x0` (owns the whole flash).
- **Under a launcher**: the app-only `poseidon-launcher.bin` into Launcher’s slot (single-app 0x170000, dual-app 0x1E0000). Never a factory image.

Step-by-step with pictures: [Install](https://wilcox101-maker.github.io/poseidon_adv/install.html). Which build fits which setup: [`docs/firmware-targets.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/firmware-targets.md). All five Cardputer build envs: [Build from source](build#cardputer).

## 05 · Status and limits — What’s proven

The hub links to both node types over ESP-NOW v2 on the bench (POS-AUDIT-127). Individual menu tools are built and CI-green but not each bench-logged — the honest per-item grading is on [Bench status](status). Known limits: the W5500 Wi-Fi/LAN driver on the hub side is still in development (SaltyJack runs on Wi-Fi STA today; see [Networking](https://wilcox101-maker.github.io/poseidon_adv/saltyjack-networking.html)); flash headroom is tight.

Keep reading
