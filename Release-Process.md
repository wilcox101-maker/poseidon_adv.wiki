# Release Process

**Canonical source:** [RELEASE_CHECKLIST.md](https://github.com/wilcox101-maker/poseidon_adv/blob/master/RELEASE_CHECKLIST.md) — the full checklist. Edit there.

Releases are published on **wilcox101-maker/poseidon_adv** (this fork), not upstream.

## The flow actually used (v0.9.0 / v0.9.1)

1. **Bump the version** — `-DPOSEIDON_VERSION` in `platformio.ini` and the fallback in `src/version.h`; then CHANGELOG, README badge, FEATURES, `docs/m5burner.json` (version/name/url/date), `docs/saltyjack-networking.*`, `release_binaries/README.md`, and `scripts/prepare_deepwater_release.ps1`.
2. **Rebuild all three Cardputer envs** so the binaries carry the new version string:
   ```
   pio run -e cardputer -e cardputer-launcher -e cardputer-launcher-dual
   ```
3. **Package** the tracked artifacts + checksums (validates each bin contains the version):
   ```
   .\scripts\prepare_deepwater_release.ps1 -Version X.Y.Z
   ```
4. **Commit, tag, push:** annotated `vX.Y.Z`, push `master` + tag.
5. **GitHub release** `vX.Y.Z` with the 5 Cardputer bins + `SHA256SUMS.txt`, plus the 3 C5 bins (`poseidon_c5_node.bin`, `trident-c5-bootloader.bin`, `trident-c5-partition-table.bin`) + their checksums/offsets.
6. **Refresh the web flasher** — copy the C5 build into `docs/flash/bin/trident-c5/` and bump `docs/flash/manifest-trident-c5.json`.

## Notes

- Wire protocol version (`POSEI_VERSION` / `C5_VERSION`) only bumps on a wire change — a SemVer bump alone does not.
- **M5Burner public catalog** is a separate manual step (authenticated WebBurner upload + M5Stack review); committing `docs/m5burner.json` does not publish a catalog entry.
- The upstream-author "personal website" steps in the checklist are upstream-specific and don't apply to the fork.
