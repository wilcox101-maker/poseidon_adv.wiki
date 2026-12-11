# Mesh — full usage

Every Mesh menu item, each with complete usage instructions drawn from the firmware itself. Back to the [menu reference index](menu).

## 00 · About — Mesh: how to use each item

A lightweight ESP-NOW peer mesh between Cardputers (PigSync), separate from the node link.

Every tool below carries its full description from the firmware’s own help, the hotkeys it reads, its implementation notes, related items and its source file. Generated from [`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp), so it matches the build. **1 items.**

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · Mesh — 1 items

Breadcrumb: **Mesh**. Mnemonic keys are on the left of each card.

### Status

**Key** `s` · *Mesh*

Live peer table + broadcast.

ESP-NOW presence beacon + peer table. Broadcasts a Yo-Ho-Ho frame every 5s with name/heap/GPS. Eviction after 30s silence. The enabler for the C5 drop-node C2 concept when those boards arrive.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mesh_status.cpp"><code>src/features/mesh_status.cpp</code></a>.</p><pre class="hdr">mesh_status — live view of the PigSync/KRAKEN ESP-NOW mesh.</pre></details>

Source: [`src/features/mesh_status.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mesh_status.cpp) · `feat_mesh()`

Keep reading
