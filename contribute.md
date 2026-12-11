# Contributing and releasing

Changes land by pull request into `master` with CI green. The maintainer reviews and merges. Here is the whole loop, plus how releases and upgrades work.

## 01 · How changes land — Issues and pull requests

1. Open an [issue](https://github.com/wilcox101-maker/poseidon_adv/issues) for a bug or idea, with your board, the build and a serial log.
2. Branch from `master`, one topic per branch.
3. Keep CI green (the firmware builds and `pio test -e native-test`). Add a native test for new pure logic.
4. Open a pull request that says what changed and how you tested it — say plainly whether you tested on hardware or only on a PC.

Bench results are what move a feature to [bench](status). To help, see [Testers](https://wilcox101-maker.github.io/poseidon_adv/testers.html).

## 02 · Testing — What to run before a PR

```
pio test -e native-test          # host logic
pio run -e <your target env>      # the build you touched
idf.py -C c5_node build          # if you touched the C5
```

Add or extend a test under [`test/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/test) for any new parser, classifier or UI calculation — that is the logic CI can check without hardware. If you changed the wire protocol, update both [`c5_node/main/proto.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/c5_node/main/proto.h) and [`src/c5_cmd.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/c5_cmd.h) together; the `static_assert`s and the monitor-table check will catch a mismatch.

## 03 · Fork discipline — Staying replayable on upstream

This repo tracks [Evil0ctopus/poseidon\_adv](https://github.com/Evil0ctopus/poseidon_adv). Fork-only work is kept as focused commits that replay whole on each upstream sync; the live ledger is [`docs/fork-status.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/fork-status.md). After any toolchain change, re-verify the PlatformIO library pin and the C5 `libnet80211` patch.

## 04 · Cutting a release — From green build to tag

1. Build the profiles, then run `scripts/prepare_deepwater_release.ps1 -Version <x.y.z>` to refresh [`release_binaries/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/release_binaries) and its SHA-256 sums.
2. Smoke-test on device with `scripts/test_deepwater_ui.ps1 -Port COM<n>`.
3. Update [`CHANGELOG.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/CHANGELOG.md) under the version, and [`src/version.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/version.h) / `platformio.ini`.
4. Follow [`RELEASE_CHECKLIST.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/RELEASE_CHECKLIST.md) for the rest; CI’s release-metadata check guards version/manifest drift.

The Dock serves the newest green `master` build automatically via [`.github/workflows/pages.yml`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/.github/workflows/pages.yml); tagged binaries go on GitHub Releases.

## 05 · Upgrading between versions — What to watch

**Flash the whole fleet on a protocol bump**

When the ESP-NOW wire version changes (currently 5), v-N and v-(N−1) do not interoperate. Flash the hub and every node from the same build. The C5’s 2 MB partition keeps the documented offsets, so NVS survives a reflash and settings carry over.

- **Launcher users**: keep installing the app-only BIN; never flash a factory image over a launcher.
- **Settings**: NVS namespaces persist across updates; a settings-schema bump is handled in-firmware (e.g. the GODZILLA settings versioning).
- **GODZILLA**: the three boards share one tree, so they upgrade together from the same release.

## 06 · Licence and credits — MIT, upstream credited

Poseidon is released under the [MIT licence](https://github.com/wilcox101-maker/poseidon_adv/blob/master/LICENSE), as is the upstream project it forks. Site fonts are self-hosted under the SIL Open Font License.

Thanks to Evil0ctopus for upstream POSEIDON, and to the projects credited on [Credits](https://wilcox101-maker.github.io/poseidon_adv/credits.html) and in the README. Third-party product names on this site describe compatibility only; no third-party logos are used.

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

Keep reading
