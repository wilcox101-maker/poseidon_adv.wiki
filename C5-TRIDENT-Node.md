# C5 TRIDENT Node (ESP32-C5)

The headless ESP-NOW companion node. The Cardputer (ESP32-S3) can't do 5 GHz or 802.15.4; TRIDENT can, and streams results back over ESP-NOW on 2.4 GHz channel 1.

**Canonical sources:**
- [`c5_node/README.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/c5_node/README.md) — build + the required `libnet80211` patch
- [`PHASE1_TIER1_HANDOFF.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/PHASE1_TIER1_HANDOFF.md) — the Tier 1 feature spec
- [`docs/specs/2026-11-05-c5-diagnostics-design.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/specs/2026-11-05-c5-diagnostics-design.md) — the diagnostics screen design

## Flashing the C5

Flash over the C5's **CH343 UART** port (VID `1A86:55D3`), **not** the native USB-JTAG (`303A:1001`) — the UART path avoids the bootloader-handshake hang. Mode dio / 80 MHz / 4 MB.

```
idf.py -C c5_node -p <UART-COM> flash
```
Offsets, if flashing the release bins by hand (esptool / web flasher):

| Asset | Offset |
| --- | --- |
| `trident-c5-bootloader.bin` | `0x2000` |
| `trident-c5-partition-table.bin` | `0x8000` |
| `poseidon_c5_node.bin` | `0x10000` |

> The C5's `libnet80211.a` filters deauth/disassoc subtypes; a fresh clone must run `tools/patch_libnet80211.sh` against the ESP-IDF install before building or on-air deauth silently does nothing. See `c5_node/README.md`.

## Features exposed on the Cardputer (menu: **C5 nodes**)

- `s` Status, `5` Scan 5G+2G, `z` Zigbee sniff (now labels Zigbee vs Thread, best-effort), `d` Deauth 5G, `p` PMKID 5G, `n` Nuke 5G+HS
- **Tier 1 passive (v0.9.1):** `r` Probe sniff, `w` Deauth detect, `h` Client hunt, `a` Activity sweep
- `g` **Diagnostics** — read-only per-node RSSI, free heap, last-seen, 5G/15.4 badges, ping RTT, channel/frames. Built from data already on the wire (HELLO/PONG/STATUS); **no protocol change, no C5 reflash**. Press `p` to re-ping.

Wire protocol is frozen at `POSEI_VERSION == C5_VERSION == 4`. A richer diagnostics path (firmware version, uptime, task high-water) is **Phase B** — a protocol flag-day — see the diagnostics spec.
