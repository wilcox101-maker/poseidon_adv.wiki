# Bench status

Poseidon only calls a feature **bench** when a pass on real hardware is recorded in the repo. This page reads the same data file as the README banner, so the two always agree.

## 01 · The three grades — What they mean

| State | Means |
| --- | --- |
| Bench | Passed on real hardware, recorded in [`docs/POS-AUDIT-LOG.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/POS-AUDIT-LOG.md), [`docs/hardware-validation.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/hardware-validation.md), or the CHANGELOG “Verified” list. |
| Host | Builds in CI and its logic passes native unit tests, but no bench pass is recorded yet. |
| Planned | Designed or proposed, not built. |

This grading is deliberately conservative: a feature being in the menu, or green in CI, does not make it bench. That is why public copy claims only what is proven.

## 02 · Live table — Graded items, straight from the repo

The engineers maintain [`docs/progress.json`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/progress.json). To help move items to bench, see [Testers](https://wilcox101-maker.github.io/poseidon_adv/testers.html) and the run sheet in [`docs/bench-run-sheet.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/bench-run-sheet.md).

Keep reading

_Graded from master `b0f59d3` on 2026-12-05. Snapshot; the [live page](https://wilcox101-maker.github.io/poseidon_adv/wiki/status.html) reads the repo in real time._

#### S3 CARDPUTER

| Item | State | Source |
| --- | --- | --- |
| ESP-NOW v2 negotiated | Bench | POS-AUDIT-127 check A (2026-12-03) |
| C5 nodes status: peers online | Bench | POS-AUDIT-127 check B |
| Scan 5G+2G via TRIDENT | Bench | POS-AUDIT-125 (2026-11-05); POS-AUDIT-127 check C |
| GODZILLA detections view | Host | POS-AUDIT-127 notes: not in the benched 0.9.2 build |
| Cardputer-Adv display rotation fix | Host | CHANGELOG Unreleased, Fixed |
| WiFi / Bluetooth menus | Host | FEATURES.md; no per-feature bench row |
| Hydra cap: Sub-GHz + nRF24 | Host | FEATURES.md; pin map confirmed, RF functions not bench-logged |
| LoRa SX1262 cap | Host | FEATURES.md |
| W5500 Ethernet (SaltyJack) | Host | FEATURES.md: driver present, bench-unverified |
| KERBEROS security key | Host | FEATURES.md |

#### C5 TRIDENT

| Item | State | Source |
| --- | --- | --- |
| ESP-NOW v2 on C5 | Bench | POS-AUDIT-127 check A: 'ESP-NOW version=2' |
| v5 link to Cardputer | Bench | POS-AUDIT-127 check B |
| 5 GHz scan, large v5 frames | Bench | POS-AUDIT-127 check C |
| 2 MB factory partition boots | Bench | POS-AUDIT-127 check E (boot half) |
| NVS survives reflash | Host | POS-AUDIT-127 check E: not yet run |
| AP clone with link alive | Host | POS-AUDIT-127 check D: not yet run |
| 5 GHz deauth / PMKID / handshake | Host | FEATURES.md C5 menu; no bench row |
| 802.15.4 / Zigbee sniff | Host | FEATURES.md C5 menu; no bench row |
| Time set from Cardputer | Host | PR #192 |

#### S3 GODZILLA

| Item | State | Source |
| --- | --- | --- |
| ESP-NOW peer of the Cardputer | Bench | POS-AUDIT-127 check B |
| ES3C28P passive BLE/Wi-Fi detection, publishing | Bench | CHANGELOG Unreleased, Verified (owner bench 2026-12-04) |
| ES3C28P UI on device | Bench | CHANGELOG Unreleased, Verified |
| 1.85B board | Host | fork-status: builds in CI |
| AMOLED-2.06 board | Host | fork-status: builds in CI |
| P1 navigation chrome | Host | CHANGELOG Unreleased; chrome-inset fix assigned |
| Touch press states | Host | PR #191 |
| Drone-AP fingerprints | Host | CHANGELOG Unreleased: sigdb_drone, native-tested |
| Ranked-list home | Planned | fork-status work order |
| P3 IMU | Planned | fork-status work order |

#### ESP-NOW PLATFORM

| Item | State | Source |
| --- | --- | --- |
| v5 wire protocol, 1024-byte frames | Bench | POS-AUDIT-127 check C |
| Roster / capability discovery | Planned | docs/proposals/2026-12-04-espnow-platform.md |
| Telemetry publish | Planned | same proposal |
| Remote I/O | Planned | same proposal |
| Byte stream | Planned | same proposal |
| Command + ack | Planned | same proposal |
| HMI kit | Planned | same proposal |
| Gateway profile | Planned | same proposal |
