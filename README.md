# Meng's Factorial Upper Bounds for Schur–van der Waerden Numbers and Moduli Improve by an Exponential Factor as t Grows

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (2026-12-31)  
**Permanent record:** https://mathpreprints.org/NLWKN.QCVWC  
**Preprint (Zenodo, v3):** https://doi.org/10.5281/zenodo.25838221  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25799443

## Abstract

For t ≥ 3, let SW(t) be the least interval length forcing a red Schur triple (allowing equal summands) or a blue t-term arithmetic progression of positive step, and let M(t) be the largest cyclic modulus admitting a sum-free set that meets every t-term progression of nonzero step (allowing repeated residues). We prove asymptotic improvements to Meng's factorial upper bounds for both quantities (3t · t! and 2^(r+1) r!, respectively, with r = ⌊t/2⌋). For intervals, gap counting and translate averaging yield an upper bound valid for every t ≥ 3 with asymptotic ratio exp(-(log(3/2) - 1/3)t + O(log t)) to Meng's bound, and for t ≥ 200,000 gap divisibility across a box of scales gives an upper bound with asymptotic ratio exp(-(log(5/3) - 2/5)t + O(log t)). For cyclic groups, a polynomial identity on roots of unity shows that for t ≥ 3 every set meeting all t-term progressions of nonzero step modulo q ≥ 2 has density at least 2/(t+1) unless q is a squarefree product of primes in ((t+1)/2, t]; its prime-square case gives an independent proof of the known exact minimum 2p - 1 for p-term progressions modulo p². Combining this whole-group density bound with Meng's signed grouping and translate averaging gives an upper bound valid for every t ≥ 3 with asymptotic ratio exp(-(log 2 - 1/2)r + O(log t)) relative to 2^(r+1) r!, improving asymptotically on the earlier saving coefficients log(3/2) - 1/3 and log(5/3) - 2/5, while all general upper estimates remain of factorial order. Separately at length 16, an explicit finite-field coefficient calculation for 66 moduli paired with the two-state recurrence for the final multiplier lowers the cyclic upper bound to M(16) ≤ 1,525,346, improving on 1,857,683 in version 2, 4,113,191 in version 1, and 17,017,969 from Meng's recurrence, without determining M(16) or SW(16).

## Contents

- `paper/schur_van_der_waerden_upper_bounds_v3.pdf`: the paper (v3, 14 pages).
- `paper/schur_van_der_waerden_upper_bounds_v3.tex`: its LaTeX source.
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
- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_schur-van-der-waerden-upper-bounds/blob/main/timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](https://github.com/david44hello/paper_schur-van-der-waerden-upper-bounds/blob/main/timestamps/v3/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-31 15:30:09 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982480** (`2026-12-31 15:56:53 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
