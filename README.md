# Quantum codes on polynomial-growth graphs without doubling

**Tight bounds and a logarithmic gain over doubling geometry.**
Ajay Andrews, Carbon AI Labs (independent researcher). ORCID [0009-0005-6387-8894](https://orcid.org/0009-0005-6387-8894).
Preprint, not peer reviewed. Licence CC BY 4.0.

## Papers

| Version | Date | DOI | Files |
|---|---|---|---|
| v2 (latest) | 31 Dec 2026 | [10.5281/zenodo.25821095](https://doi.org/10.5281/zenodo.25821095) | [PDF](v2/Andrews_2026_QEC_polynomial_growth_v2.pdf), [LaTeX](v2/Andrews_2026_QEC_polynomial_growth_v2.tex) |
| v1 | 26 Dec 2026 | [10.5281/zenodo.25646899](https://doi.org/10.5281/zenodo.25646899) | [PDF](v1/Andrews_2026_QEC_polynomial_growth_v1.pdf), [LaTeX](v1/Andrews_2026_QEC_polynomial_growth_v1.tex) |
| All versions | | [10.5281/zenodo.25646898](https://doi.org/10.5281/zenodo.25646898) | |
| alphaXiv | 31 Dec 2026 | [alphaxiv.org/abs/2612.quantum-codes-polynomial-growth-graphs](https://www.alphaxiv.org/abs/2612.quantum-codes-polynomial-growth-graphs) | discussion page (v2 PDF) |

Site page: [carbonailabs.in/papers/quantum-codes-polynomial-growth/](https://carbonailabs.in/papers/quantum-codes-polynomial-growth/)

## What the paper shows

Lu and Ding ([arXiv:2612.02388](https://arxiv.org/abs/2612.02388)) proved that a stabilizer code whose connectivity graph has polynomial growth |B(v,r)| = O(r^β) **and** is doubling obeys d = O(n^(1−1/β)) and k·d^(2/(β−1)) = O(n), and asked what happens without doubling.

| Claim | Statement | Status |
|---|---|---|
| Theorem A | Polynomial growth alone (β > 1): d = O(n^(1−1/β) log n) and k·d^(2/(β−1)) = O(n log^(2+2/(β−1)) n) | proved |
| Theorem B | For every β > 2: explicit non-doubling qLDPC families with growth O(r^β), d = Θ(n^(1−1/β) log n), k = Θ(n^(1−2/β) log² n). Both bounds of A are tight. | proved |
| Property 5 (v2) | Any placement in Z^D, at most m qubits per site (sparse layouts included), generator range R: d ≤ c·R·n^(1−1/D) | proved |
| Property 6 (v2) | For integer β ≥ 3, any such placement of the Theorem B codes in Z^β needs checks of range Ω(log n) | proved |
| Open | How many checks must be long, and whether range O(log n) suffices | open |

"Proved" means proved in the note; no referee has checked it yet.

**Dependencies** (results used, not reproved): existence of good square-complex qLDPC codes (DHLV / Lin–Wills–Hsieh); LWH Lemma 4.2 and Claim 3.2; Lu–Ding Lemma 3.3 (prefix criterion) and Theorem 1.1(2) (only to conclude non-doubling); the standard correctability facts (Bravyi–Terhal, Bravyi–Poulin–Terhal); the sphere-separator theorem of Miller–Teng–Thurston–Vavasis (v2, Section 5 only).

**Changes from v1.** Section 5 (Properties 5 and 6) and item (C) of the abstract are new. They answer a question raised by Y. Lu and X. Ding after reading v1: whether the codes of Theorem B can be realised geometrically locally in Z^β. Nothing in v1's results has changed.

## Use of AI tools

Literature search, drafting and checking of the proofs were done with an AI assistant (Claude, Anthropic; harness Claude Code) under the author's direction. The author takes full responsibility for every statement. No human referee has checked the paper. Corrections are welcome and are credited by name.

## Build

`tectonic -X compile v2/Andrews_2026_QEC_polynomial_growth_v2.tex`

## Checksums

SHA-256 of every paper file is in [SHA256SUMS.txt](SHA256SUMS.txt). Check with `sha256sum -c SHA256SUMS.txt`.

## Related work by the author

- SAT and growth dimension (same separator mechanism, n^(1−1/d) log n): [10.5281/zenodo.25014182](https://doi.org/10.5281/zenodo.25014182), repo [itsmecarbon/sat-growth-dimension](https://github.com/itsmecarbon/sat-growth-dimension)
