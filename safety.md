# Safety and legal use

Poseidon is an educational wireless-auditing lab. It is powerful because it is real, which is exactly why where and how you use it matters.

## 01 · The rule — Authorized use only

Use Poseidon only on **your own equipment**, or on networks and devices where you have **written authorization** to test. That single rule sits above every feature in the firmware.

- Do not use it for unauthorized access, interference, jamming or disruption of networks or devices you do not own.
- You are responsible for complying with local radio and computer-misuse law (FCC, Ofcom, ETSI and equivalents).
- Captured data — handshakes, probes, logs — can contain personal information. Handle and store it lawfully, and delete it when you are done.
- If you are unsure whether a use is allowed, treat it as **not allowed**.

## 02 · Transmit vs receive — Why the distinction matters

Listening and transmitting are not the same, legally or practically.

- **Passive** tools (scan, sniff, detect, analyse) only receive. GODZILLA is passive by design. Receiving signals around you is generally permitted, though what you do with the data still matters.
- **Active** tools transmit: deauth, beacon spam, Sub-GHz replay, jamming, BadUSB and the rest. These can disrupt real services and are the ones that need owned hardware or written permission.

**Jamming and Sub-GHz transmit**

Intentional jamming and many Sub-GHz transmissions are illegal in most countries even on your own property, because they spill onto shared spectrum. Treat the jammer and raw-transmit tools as bench-only, on dummy loads or shielded setups, and know your local rules first.

## 03 · Operating as RF gear — No arming step

Poseidon is operated as professional RF gear: there is no SAFE/ARMED step in front of a transmit (the interlock was removed in v0.9.3). That puts the responsibility on the operator, not a toggle. The authorized-use rule is what binds every transmission — the convenience of always-on transmit does not loosen it.

Security tooling on this project is framed for authorized testing on your own equipment. There is no surveillance or evasion angle: the detection features (GODZILLA, the surveillance and tracker detectors) exist to find devices around *you*.

## 04 · Responsible handling — After a session

- Mask or omit identifiers (SSIDs, MACs, locations) when you share logs or screenshots — the project does this in its own materials.
- Keep captures only as long as you need them for the authorized task.
- Use Lab mode (Tools → Lab mode) to learn the techniques against guided, self-checking exercises rather than live targets.

Fuller guidance is on the site’s [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) page and the upstream Legal & Responsible Use notes.

Keep reading
