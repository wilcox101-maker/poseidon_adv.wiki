# ESP-NOW protocol

The link between the hub and its nodes is ESP-NOW v2 carrying Poseidon’s own frames, protocol version 5. The authoritative definition is [`proto.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/c5_node/main/proto.h); this page is a readable mirror of it.

## 01 · The frame — Header and variable payload

```
typedef struct __attribute__((packed)) {
    uint32_t magic;        // 0x504F5345, "POSE"
    uint8_t  version;      // 5
    uint8_t  type;         // message type (below)
    uint16_t seq;
    uint16_t payload_len;  // bytes of payload actually sent
    uint8_t  payload[1024];
} posei_msg_t;             // 10-byte header
```

- **Variable length.** A sender transmits only the 10-byte header plus `payload_len` bytes (`posei_wire_len()`), not the whole struct.
- **1024-byte ceiling.** v4 was 230. The whole frame stays inside ESP-NOW v2’s 1490-byte limit, which leaves room for untruncated EAPOL and large scan batches.
- **Checked in order.** A receiver validates `magic` then `version == 5`, then dispatches on `type`, dropping unknown types. That is what makes new types additive.
- **Wire state.** Type and family numbers are append-only, never renumbered.

## 02 · Message types — Commands and responses

| Range | Direction | Types |
| --- | --- | --- |
| `1` | node → hub | Announcement (“Yo-Ho-Ho”): node name, role, radios, capability bits |
| `10–27` | hub → node | Commands: ping, scans (5 GHz, 2.4 GHz, Zigbee), PMKID / handshake capture, client and probe recon, deauth-detect, spectrum sweep, beacon spam / CIW / AP-clone / Karma, stop, set time |
| `40–49` | node → hub | Responses: pong, AP and Zigbee records, status, PMKID / handshake, STA and probe records, deauth hits, spectrum batches |
| `60–61` | GODZILLA → hub | Detection batches: Wi-Fi (60) and BLE (61) |

The exact numbers are the `POSEI_TYPE_*` enum in [`c5_node/main/proto.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/c5_node/main/proto.h). The [link monitor](https://wilcox101-maker.github.io/poseidon_adv/monitor/)’s decoder table is generated from both headers by [`tools/gen_monitor_protocol.py`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/tools/gen_monitor_protocol.py), and CI fails if it drifts.

## 03 · Announcement — posei\_yohoho\_t

Carried in the type-1 frame. `caps` is the capability bitfield below.

| Type | Field | Note |
| --- | --- | --- |
| `char` | `name[12]` |  |
| `uint32_t` | `heap_kb` |  |
| `uint8_t` | `role` |  |
| `uint8_t` | `has_5g` |  |
| `uint8_t` | `has_ieee802154` |  |
| `uint8_t` | `caps` | POSEI\_CAP\_\* bitfield (0 = legacy node) |

## 04 · Capabilities — posei\_yohoho\_t.caps bits

| Bit | Hex | Capability |
| --- | --- | --- |
| `POSEI_CAP_WIFI24` | `0x01` | 2.4 GHz Wi-Fi radio |
| `POSEI_CAP_WIFI5` | `0x02` | 5 GHz Wi-Fi radio (C5/Trident) |
| `POSEI_CAP_BLE` | `0x04` | BLE radio |
| `POSEI_CAP_154` | `0x08` | 802.15.4 (Zigbee/Thread) |
| `POSEI_CAP_SUBGHZ` | `0x10` | sub-GHz receiver module (CC1101) |
| `POSEI_CAP_NFC` | `0x20` | NFC/RFID module (PN532) |
| `POSEI_CAP_TXARM` | `0x40` | carries TX-arm gated offensive ops |
| `POSEI_CAP_ETH` | `0x80` | wired Ethernet uplink (NODE-HOST, W5500) |

## 05 · Detections — GODZILLA’s publish contract

Types 60/61 carry a node id, a count, then that many 10-byte entries (at most 64 per batch). The consumer checks `payload_len` against `count` before reading. Full contract: [`docs/godzilla-detection-publish-contract.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/godzilla-detection-publish-contract.md).

```
wifi_det { u8 node_id; u8 count; entry[count]; }   // entry: bssid[6], channel, rssi, family, flags
ble_det  { u8 node_id; u8 count; entry[count]; }   // entry: addr[6], addr_type, rssi, family, flags
```

## 06 · Detection families — POSEI\_DET\_FAM\_\*

| Value | Family | Note |
| --- | --- | --- |
| 0 | `POSEI_DET_FAM_UNKNOWN` |  |
| 1 | `POSEI_DET_FAM_WIFI_AP` |  |
| 2 | `POSEI_DET_FAM_WIFI_STA` |  |
| 3 | `POSEI_DET_FAM_BLE_GENERIC` |  |
| 4 | `POSEI_DET_FAM_FINDMY` |  |
| 5 | `POSEI_DET_FAM_AIRTAG` |  |
| 6 | `POSEI_DET_FAM_IBEACON` |  |
| 7 | `POSEI_DET_FAM_REMOTEID` |  |
| 8 | `POSEI_DET_FAM_FLOCK` |  |
| 9 | `POSEI_DET_FAM_RAVEN` | Raven / ShotSpotter (BLE) |
| 10 | `POSEI_DET_FAM_TILE` | Tile tracker (BLE) |
| 11 | `POSEI_DET_FAM_SMARTTAG` | Samsung SmartTag (BLE) |
| 12 | `POSEI_DET_FAM_SKIMMER` | Bluetooth card skimmer (BLE/SPP) |
| 13 | `POSEI_DET_FAM_CAMERA` | covert / IP camera (Wi-Fi OUI) |
| 14 | `POSEI_DET_FAM_LE_EQUIP` | LE body-cam / equipment (low-conf.) |
| 15 | `POSEI_DET_FAM_ALPR` | non-Flock ALPR (low-conf.) |
| 16 | `POSEI_DET_FAM_SMARTGLASS` | recording smart glasses (BLE) |

## 07 · Example payloads — A few request/response structs

Rendered from [`c5_node/main/proto.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/c5_node/main/proto.h). These are representative, not the full set.

#### Access point record (scan response)

| Type | Field | Note |
| --- | --- | --- |
| `uint8_t` | `bssid[6]` |  |
| `uint8_t` | `channel` |  |
| `int8_t` | `rssi` |  |
| `uint8_t` | `auth` |  |
| `uint8_t` | `is_5g` | 0 = 2.4, 1 = 5, 2 = 6 |
| `char` | `ssid[33]` |  |

#### Deauth request

| Type | Field | Note |
| --- | --- | --- |
| `uint8_t` | `bssid[6]` |  |
| `uint8_t` | `channel` |  |
| `uint8_t` | `bcast_all` |  |
| `uint16_t` | `duration_ms` |  |

#### Set time (hub → node)

| Type | Field | Note |
| --- | --- | --- |
| `uint32_t` | `epoch` | UTC seconds |
| `int16_t` | `tz_offset_min` | local offset from UTC, display only |

Keep reading
