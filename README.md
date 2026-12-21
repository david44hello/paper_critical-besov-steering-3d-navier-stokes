# Tiny Critical Besov Changes Steer 3D Navier–Stokes Flows Anywhere and Trigger Prescribed Self-Similar Blow-Up

**Author:** Dave Goel ([ORCID: 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Release:** `v3` (December 20, 2026 — Zenodo draft reserved 2026-12-21, 03:16 UTC; adds live Palomar registration citation for Theorem 1.2 only; mathematics and Lean 4 formalization unchanged from `v2`; first version December 20, 2026)  
**Preprint:** [Zenodo (`v3`): 10.5281/zenodo.25470090](https://doi.org/10.5281/zenodo.25470090) · [Latest version (Zenodo): 10.5281/zenodo.25456571](https://doi.org/10.5281/zenodo.25456571)  
**GitHub release tag:** [`v3`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/v3) · **Cryptographic timestamp proofs:** [`timestamps/` on `main`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/main/timestamps)

[Read the `v3` paper](paper/critical_besov_steering_3d_navier_stokes_v3.pdf) · [`v3` LaTeX source](paper/critical_besov_steering_3d_navier_stokes_v3.tex)

## Summary

For the unforced three-dimensional periodic Navier–Stokes equations, arbitrarily small smooth perturbations of the initial velocity in the critical Besov space `Ḃ⁻¹_{∞,q}` (`2 < q ≤ ∞`) can steer a smooth flow arbitrarily close in `H¹` to any smooth divergence-free target of the same mean in arbitrarily short time, uniformly and continuously over compact families while preserving any finite set of initial Fourier coefficients. In particular, smooth initial data yielding global smooth solutions are unconditionally dense in these norms. Assuming the stated nonzero backward discretely self-similar profile of Alpöge and Buckmaster, smooth initial data with any prescribed sufficiently short smooth lifespan are also dense. The threshold `q = 2` is sharp by small-data regularity (more generally, the dividing condition for symmetric dyadic sequence norms is control of the square sum). These results are verified in Lean.

## Lean 4 Verification & Palomar Registration

- **Full Lean 4 formalization (`v3`, identical to `v2`, 14 compared statements):** [`lean/`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/v3/lean) — These results are verified in Lean 4 (`v4.35.0`, Mathlib `v4.35.0`) given the stated hypotheses, checked with `lake comparator` using `nanoda 0.4.32`: **6 of 14** checked statements are proved unconditionally (Theorem 1.2 with both alternatives, its symmetric-norm and nonzero-mean extension, Lemma 2.1, the Section 3.1 smooth–mild equivalence, the `ℓ^q` criterion, and the dyadic partition witness), and **8** (the global and regularity results in Theorem 1.1, Lemma 4.1, and the prescribed-lifespan results in Theorem 1.1) are proved from explicit analytic hypotheses (Koch–Tataru and Jaswal estimates, dyadic heat bounds, the nonzero Section 4 profile and Alpöge–Buckmaster analytic results, Brouwer's fixed-point theorem, smooth-family Fourier continuity, and a uniform dyadic multiplier bound for finite-`q` extensions) passed as theorem inputs rather than custom Lean axioms; the numerical profile certificate was not checked.
- **Palomar registration (`v2.01`, Theorem 1.2 only):** [PALOMAR-2026-12-21-000014 v1](https://palomar-registry.org/entry?id=PALOMAR-2026-12-21-000014&version=1) on [`v2.01/lean`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/v2.01/lean) — registers **1 selected statement**: Theorem 1.2 only (`CriticalBesovNS.Registry.thm_1_2_uniform_steering`, both steering alternatives for continuous target families and data, each with its own common time), excluding prescribed-lifespan, blow-up, profile, density, and extension claims.

See [`lean/README.md`](lean/README.md), [`lean/CLAIM_MAP.tsv`](lean/CLAIM_MAP.tsv), and [`comparator/README.md`](comparator/README.md) for verification instructions and theorem-by-theorem cross-references.

## Contents

- `paper/critical_besov_steering_3d_navier_stokes_v3.pdf` — Preprint PDF (`v3`, 9 pages; MD5 `890eca80b9a94dc02f6ee8d579a0c514`)
- `paper/critical_besov_steering_3d_navier_stokes_v3.tex` — Complete standalone LaTeX source (`v3`; MD5 `b1577e030cfdee38b815d4dce0c45d26`)
- `lean/` — Lean 4 (`v4.35.0`) formalization (`14` compared statements: `6` unconditional + `8` from explicit theorem inputs)
- `comparator/` — Sandboxed `lake comparator` challenge (`Challenge.lean`), configuration (`comparator.json`), and guide (`nanoda 0.4.32`)
- `CITATION.cff` — Citation metadata
- `SHA256SUMS` — SHA-256 checksums for the `v3` release files (excluding `timestamps/`)

## How to Verify

From the repository root:

```bash
sha256sum -c lean/FROZEN_STATEMENTS_SHA256SUMS
(cd lean && bash scripts/check.sh)
```

For the sandboxed comparator check, see [`comparator/README.md`](comparator/README.md).

## License

- Manuscript (`paper/`): Copyright (C) Dave Goel 2026–present. All rights reserved.
- Lean 4 formalization companion, comparator configuration, and repository documentation (`lean/`, `comparator/`, and root documentation): Copyright (C) Dave Goel 2026–present. Licensed under the Apache License, Version 2.0; see [`LICENSE`](LICENSE), [`LICENSE-APACHE`](LICENSE-APACHE), and [`NOTICE`](NOTICE).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](timestamps/v2/SHA256SUMS.txt) (34 files: PDF, source archive, lean/, comparator/) | RFC 3161 (DigiCert): `2026-12-20 18:59:21 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980971** (`2026-12-20 19:20:01 UTC`)
- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (34 files: PDF, source archive, lean/, comparator/) | RFC 3161 (DigiCert): `2026-12-21 03:38:02 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981015** (`2026-12-21 04:03:35 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
