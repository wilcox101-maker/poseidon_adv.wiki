# Nodes and the link

The hub and its nodes form a small fabric over ESP-NOW. There is no pairing and no cloud — just broadcasts on a shared channel.

## 01 · How a node joins — Announcements, no pairing

Every node broadcasts an announcement frame (named "Yo-Ho-Ho") every few seconds, carrying its name, role and a bitfield of capabilities (which radios it has). The hub keeps a peer table from these and lists each node under **Nodes** on the main menu. Nothing is paired or stored: power a node down and it simply ages out of the list.

The hub merges detections from every GODZILLA in range into one view (**Nodes → GODZILLA dets**), attributing each to its node by mapping the node id in the payload back to the sender through the peer table.

## 02 · Capabilities — What a node advertises

The announcement’s capability bits tell the hub what a node can do, so it only offers commands the node can run:

| Bit | Capability |
| --- | --- |
| `POSEI_CAP_WIFI24` | 2.4 GHz Wi-Fi radio |
| `POSEI_CAP_WIFI5` | 5 GHz Wi-Fi radio (C5/Trident) |
| `POSEI_CAP_BLE` | BLE radio |
| `POSEI_CAP_154` | 802.15.4 (Zigbee/Thread) |
| `POSEI_CAP_SUBGHZ` | sub-GHz receiver module (CC1101) |
| `POSEI_CAP_NFC` | NFC/RFID module (PN532) |
| `POSEI_CAP_TXARM` | carries TX-arm gated offensive ops |
| `POSEI_CAP_ETH` | wired Ethernet uplink (NODE-HOST, W5500) |

These are defined in [`c5_node/main/proto.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/c5_node/main/proto.h). Full frame detail is on the [protocol page](protocol).

## 03 · Version matching — Why you flash everything together

**v5 and v4 do not interoperate**

The link carries a protocol version (currently 5). Both chips log `esp_now_get_version()` at boot. A v5 hub and a v4 node will not understand each other, so after any upgrade flash every board from the same build. See [Upgrading between versions](contribute#upgrading).

New message and detection types are added without a flag day: a receiver checks the magic and version first and drops any type it does not know, so a newer hub and an older node still share what they both understand.

## 04 · Watching the link — The serial link monitor

When a node won’t appear, or you want to see the traffic, the [link monitor](https://wilcox101-maker.github.io/poseidon_adv/monitor/) opens the hub, GODZILLA and TRIDENT serial ports at once in Chrome or Edge, labels each from its boot banner, decodes the link lines against the v5 protocol table, matches hub commands to node responses, and flags announcement gaps, out-of-memory errors and unknown commands. It can export a masked log. Guide: [`docs/link-monitor.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/link-monitor.md).

Common link problems, with fixes: [Troubleshooting → Nodes](troubleshooting#nodes).

Keep reading
