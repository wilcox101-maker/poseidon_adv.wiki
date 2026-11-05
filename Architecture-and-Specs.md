# Architecture & Specs

Design specs live in [`docs/specs/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/docs/specs) — edit them there. This page is an index.

| Spec | What it covers |
| --- | --- |
| [C5 diagnostics design (2026-11-05)](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/specs/2026-11-05-c5-diagnostics-design.md) | The Cardputer C5 diagnostics screen — Phase A (zero protocol change) and Phase B (a `RESP_DIAG` flag-day). See **[[C5 TRIDENT Node]]**. |
| [Kerberos FIDO2 design (2026-07-01)](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/specs/2026-07-01-kerberos-fido2-design.md) | FIDO2 / U2F design. |
| [Kerberos Phase 2 CTAP2 (2026-07-03)](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/specs/2026-07-03-kerberos-phase2-ctap2-design.md) | CTAP2 phase-2 design. |
| [Heap stability design (2026-07-09)](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/specs/2026-07-09-heap-stability-design.md) | Heap-stability work. |

## Related architecture docs (repo root / `docs/`)

- [`PHASE1_TIER1_HANDOFF.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/PHASE1_TIER1_HANDOFF.md) — C5 Tier 1 passive-feature implementation spec
- [`docs/firmware-targets.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/firmware-targets.md) — build targets
- [`docs/fork-status.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/fork-status.md) — fork vs upstream divergence ledger
- The wire protocol is defined in `c5_node/main/proto.h` (C5) and mirrored in `src/c5_cmd.h` (S3); both reject a version mismatch.

> Spec dates are the authoring date, not a ship date. Treat each as a proposal unless the Changelog records it as shipped.
