# Meng's Factorial Upper Bounds for Schur–van der Waerden Numbers and Moduli Improve by an Exponential Factor as t Grows

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (2026-12-30)  
**Permanent record:** https://mathpreprints.org/NLWKN.QCVWC  
**Preprint (Zenodo, v2):** https://doi.org/10.5281/zenodo.25806074  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25799443

## Abstract

For t ≥ 3, let SW(t) be the least interval length forcing a red Schur triple (allowing equal summands) or a blue t-term arithmetic progression of positive step, and let M(t) be the largest cyclic modulus admitting a sum-free set that meets every t-term progression of nonzero step (allowing repeated residues). We prove asymptotic improvements to Meng's factorial upper bounds for both quantities (3t · t! and 2^(n+1) n!, respectively, with n = t for intervals and n = ⌊t/2⌋ for cyclic groups). Across all t ≥ 3, counting gaps between successive red points across step sizes locates a progression or coset of red density exceeding 3/(2(t+1)), and averaging translates along it replaces roughly the top third of Meng's grouping recurrence, giving ratio exp(-(log(3/2) - 1/3)n + O(log t)) to Meng's bounds. For t ≥ 200,000, relating first returns at different steps by divisibility and averaging over scales to handle interval endpoints increases the density threshold to 5/(3t), replacing asymptotically two fifths of the recurrence and improving the asymptotic ratio to exp(-(log(5/3) - 2/5)n + O(log t)), while the resulting upper bounds still grow factorially. Separately, a self-contained divisibility argument at length 16 (without Pollard's theorem) lowers the cyclic upper bound to M(16) ≤ 1,857,683, improving on 4,113,191 in version 1 and 17,017,969 from Meng's recurrence, without determining M(16) or SW(16).

## Contents

- `paper/schur_van_der_waerden_upper_bounds_v2.pdf`: the paper (v2, 11 pages).
- `paper/schur_van_der_waerden_upper_bounds_v2.tex`: its LaTeX source.
- `lean/`: placeholder folder (will hold the Lean proof of this paper when available).
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_schur-van-der-waerden-upper-bounds/blob/main/timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](https://github.com/david44hello/paper_schur-van-der-waerden-upper-bounds/blob/main/timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 16:40:07 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982330** (`2026-12-30 16:58:36 UTC`)
- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_schur-van-der-waerden-upper-bounds/blob/main/timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](https://github.com/david44hello/paper_schur-van-der-waerden-upper-bounds/blob/main/timestamps/v2/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 20:00:08 UTC` (verified) | Bitcoin (OpenTimestamps): Pending Bitcoin confirmation (submitted `2026-12-30 20:00 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
