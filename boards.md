# Adding a GODZILLA board

GODZILLA already runs on three boards from one source tree. Adding a fourth is mostly data: a pin header, a build env, and the right capability flags. Here is the shape of it, from how the existing three are wired.

## 01 · The dispatch — One tree, many boards

[`godzilla_node/main/gz_board.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/godzilla_node/main/gz_board.h) includes one header per board, chosen by a build-time define (`GZ_BOARD_185B`, `GZ_BOARD_AMOLED206`, `GZ_BOARD_ES3C28P`). Each header gives the pin map and sets `GZ_BOARD_HAS_*` flags for the parts the board has (RTC, IMU, PMIC, SD type). A part a board lacks is compiled out, so the UI never shows a reading it can’t take.

## 02 · Steps — What a new board needs

1. **Pin header** — add `gz_board_<name>.h` with the LCD, touch, and (if present) RTC/IMU/PMIC/SD pins, cited to the board’s wiki, collision-guarded.
2. **Capability flags** — set `GZ_BOARD_HAS_RTC / _IMU / _PMIC` and the SD type; pick `GZ_BOARD_DISPLAY` and `GZ_BOARD_TOUCH` back ends.
3. **Display back end** — reuse an existing one (ST77916, CO5300 AMOLED, ILI9341V) or add `gz_display_<driver>.cpp` with the vendor init table in `gz_panel_tables.h`.
4. **Touch back end** — CST816S or the FocalTech parser (FT3168 / FT6336G) behind `gz_touch.h`, INT-gated, non-fatal if absent.
5. **Geometry** — nothing usually: `gz_geom.h` scales every screen from `min(W,H)`, so layouts fit new sizes.
6. **Build env** — add `[env:godzilla-<name>]` in [`platformio.ini`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/platformio.ini) with the define, and a Launcher variant if wanted.
7. **Announcement name** — give the node a short Yo-Ho-Ho name (e.g. `GODZILLA28`).
8. **Native test** — add `test/test_godzilla_board_<name>` that checks the pin map has no collisions, so CI guards it.

## 03 · Reference — The existing three as templates

| Board | Display / touch | Sensors |
| --- | --- | --- |
| 1.85B (round) | ST77916 QSPI / CST816S | RTC, IMU, SDMMC |
| AMOLED-2.06 | CO5300 QSPI / FT3168 | RTC, IMU, AXP2101 PMIC, SPI SD |
| ES3C28P (2.8″) | ILI9341V SPI / FT6336G | battery volts only; SDMMC |

Each is a header + env + test you can copy. Full build detail is in [`godzilla_node/README.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/godzilla_node/README.md), and the porting notes for the existing boards are under [`docs/proposals/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/docs/proposals).

**Why it’s mostly data**

The UI, classifiers, batching and link are board-independent and native-tested. A new board touches the pin map, the display/touch back end and the capability flags — not the detection logic — so a port is low-risk and a CI pin-map test catches the easy mistakes.

Keep reading
