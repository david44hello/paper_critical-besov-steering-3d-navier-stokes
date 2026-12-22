# Tiny Critical Besov Changes Steer 3D Navier–Stokes Flows Almost Anywhere, Almost Instantly

**Author:** Dave Goel ([ORCID: 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v5` (2026-12-22, 10:00 UTC). The introduction is revised. The mathematics and the Lean 4 files are unchanged from v4.  
**Preprint:** [Zenodo (`v5`)](https://doi.org/10.5281/zenodo.25520891) · [latest version (Zenodo)](https://doi.org/10.5281/zenodo.25456571) · [Hexagon 2612.05115](https://hexagonmath.org/2612.05115) · [MathPreprints FLEIF.VKPHN](https://mathpreprints.org/FLEIF.VKPHN)  
**GitHub release tag:** [`v5`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/v5) · **Timestamp proofs:** [`timestamps/` on `main`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/main/timestamps)

[Read the `v5` paper](paper/critical_besov_steering_3d_navier_stokes_v5.pdf) · [`v5` LaTeX source](paper/critical_besov_steering_3d_navier_stokes_v5.tex)

## Abstract

We study the unforced three-dimensional periodic Navier–Stokes equations with smooth initial velocity. For 2 < q ≤ ∞ we prove that arbitrarily small smooth changes of the initial velocity in the norm of the critical Besov space `Ḃ⁻¹_{∞,q}` can steer the flow arbitrarily close in `H¹` to any smooth divergence-free target of the same mean, in arbitrarily short time. Over compact families of targets we can choose the initial data continuously, with a uniform approximation at a common time, and we can keep any finite set of initial Fourier coefficients fixed. It follows that data with global smooth solutions are dense among smooth data in these norms. If the nonzero backward discretely self-similar profile of Alpöge and Buckmaster exists, then data with any prescribed sufficiently short smooth lifespan are dense as well. This second density fails for 1 ≤ q ≤ 2, since all small smooth data then have global smooth solutions by Koch and Tataru.

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/v5/lean (checked with `lake comparator` using `nanoda` 0.4.32; Palomar entry PALOMAR-2026-12-21-000014 v1 at https://palomar-registry.org/entry?id=PALOMAR-2026-12-21-000014&version=1 registers 1 selected statement, Theorem 1.2 only (both steering alternatives for continuous target families and data, each with its own common time), excluding prescribed-lifespan, blow-up, profile, density, and extension claims, on tag https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/v2.01/lean ). 6 of 14 checked statements are proved unconditionally (Theorem 1.2 with both alternatives, its symmetric-norm and nonzero-mean extension, Lemma 2.1, the Section 3.1 smooth–mild equivalence, the l^q criterion of Section 1.1, and the dyadic partition witness), and 8 (four statements for Theorem 1.1(a) and (c) with their extensions, Lemma 4.1, and three statements for Theorem 1.1(b) with its extensions) are proved from explicit analytic hypotheses (Koch–Tataru and Jaswal estimates and dyadic heat bounds for Theorem 1.1(a) and (c), the nonzero Section 4 profile (whose numerical certificate is not checked) and Alpöge–Buckmaster analytic results for Lemma 4.1 and Theorem 1.1(b), Brouwer's fixed-point theorem and smooth-family Fourier continuity for Theorem 1.1(b), and a uniform dyadic multiplier bound for the finite-q extensions) passed as theorem inputs (not formalized in Lean, and not custom Lean axioms).

## Contents

- `paper/critical_besov_steering_3d_navier_stokes_v5.pdf` — the paper, version `v5` (13 pages; MD5 `5e920ec3146fc637ab1e78e0bc849859`)
- `paper/critical_besov_steering_3d_navier_stokes_v5.tex` — LaTeX source (MD5 `1f33b95bfd6f96b3c43a90cb06d306dc`), with the figures `paper/fig1_norm_plane.pdf` and `paper/fig2_wave_schedule.pdf`
- `lean/` — Lean 4 (`v4.35.0`, Mathlib `v4.35.0`) formalization, unchanged from `v4`; see [`lean/README.md`](lean/README.md) and [`lean/CLAIM_MAP.tsv`](lean/CLAIM_MAP.tsv)
- `comparator/` — `lake comparator` challenge, unchanged from `v4`; see [`comparator/README.md`](comparator/README.md)
- `CITATION.cff` — citation metadata
- `SHA256SUMS` — checksums of the `v5` release files

## How to Verify

From the repository root:

```bash
sha256sum -c lean/FROZEN_STATEMENTS_SHA256SUMS
(cd lean && bash scripts/check.sh)
```

## License

- Manuscript (`paper/`): Copyright (C) Dave Goel 2026–present. All rights reserved.
- Lean 4 formalization, comparator configuration and repository documentation: Copyright (C) Dave Goel 2026–present. Licensed under the Apache License, Version 2.0; see [`LICENSE`](LICENSE), [`LICENSE-APACHE`](LICENSE-APACHE), and [`NOTICE`](NOTICE).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/main/timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/main/timestamps/v2/SHA256SUMS.txt) (34 files: PDF, source archive, lean/, comparator/) | RFC 3161 (DigiCert): `2026-12-20 18:59:21 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980971** (`2026-12-20 19:20:01 UTC`)
- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/main/timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/main/timestamps/v3/SHA256SUMS.txt) (34 files: PDF, source archive, lean/, comparator/) | RFC 3161 (DigiCert): `2026-12-21 03:38:02 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981015** (`2026-12-21 04:03:35 UTC`)
- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/main/timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/main/timestamps/v4/SHA256SUMS.txt) (33 files: PDF, source archive, lean/, comparator/) | RFC 3161 (DigiCert): `2026-12-22 07:30:14 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981148** (`2026-12-22 08:45:20 UTC`)
- **`v5`** — [`timestamps/v5/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/main/timestamps/v5/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v5/SHA256SUMS.txt`](https://github.com/david44hello/paper_critical-besov-steering-3d-navier-stokes/tree/main/timestamps/v5/SHA256SUMS.txt) (33 files: PDF, source archive, lean/, comparator/) | RFC 3161 (DigiCert): `2026-12-22 10:02:55 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981159** (`2026-12-22 10:29:32 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
