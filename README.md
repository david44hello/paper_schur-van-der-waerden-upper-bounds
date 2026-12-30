# Meng's Factorial Upper Bounds for Schur–van der Waerden Numbers and Moduli Improve by an Exponential Factor as t Grows

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-30)  
**Permanent record:** https://mathpreprints.org/NLWKN.QCVWC  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25799444  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25799443

## Abstract

For t ≥ 3, let SW(t) be the least interval length forcing a red Schur triple (allowing equal summands) or a blue t-term arithmetic progression of positive step, and let M(t) be the largest cyclic modulus admitting a sum-free set that meets every t-term progression of nonzero step (allowing repeated residues). We prove asymptotic improvements to Meng's factorial upper bounds for both quantities. With n = t in the interval problem and n = ⌊t/2⌋ in the cyclic problem, the ratio of our explicit upper estimate to Meng's bound (3t · t! and 2^(n+1) n!, respectively) is exp(-(log(3/2) - 1/3)n + O(log t)), while the resulting upper bounds still grow factorially. The proof counts gaps between successive red points across step sizes to locate a single progression or coset of red density exceeding 3/(2(t+1)), and then averages translates along it to replace roughly the top third of Meng's grouping recurrence at lower cost. A separate self-contained refinement at length 16, using Pollard's truncated representation inequality and a finite composite check, gives M(16) ≤ 4,113,191 in place of 17,017,969 from Meng's recurrence, without determining M(16) or SW(16).

## Contents

- `paper/schur_van_der_waerden_upper_bounds_v1.pdf`: the paper (v1, 7 pages).
- `paper/schur_van_der_waerden_upper_bounds_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 16:40:07 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982330** (`2026-12-30 16:58:36 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
