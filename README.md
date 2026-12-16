# FORM-21022: Total and Individual Displacements for Tree and Mapping Parking Functions

[![Verify Lean 4](https://github.com/sntntHb/parking-trees-displacement-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/parking-trees-displacement-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264750.svg)](https://doi.org/10.5281/zenodo.25264750)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234963-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4963)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Standalone, first-principles Lean 4 (`v4.36.0`, `Init`-only, zero external imports) formalization and independent Python verification resolving **Open Problem (4)** of Lackner & Panholzer (2016) as highlighted in A. Srakar (2025), *"Short survey of results and open problems for parking problems on random trees"* ([arXiv:2505.15826](https://arxiv.org/abs/2505.15826), Sections 3 and 5).

## Problem Statement

In [arXiv:2505.15826](https://arxiv.org/abs/2505.15826) (Section 3, Open Problem (4); restated in Section 5), the survey highlights the open problem of analyzing **total displacement** (total driving distance of all drivers) and **individual displacements** (driving distance of the $k$-th driver) for $(n, m)$-tree parking functions and $(n, m)$-mapping parking functions.

## Main Results

1. **Exact $n$-to-$1$ Joint Individual Displacement Equivalence (Lean 4, all $n \ge 1, m \ge 0$)**:
   For every $n \ge 1$, every $m \ge 0$, and every predicate $P$ on the individual displacement vector $`\mathbf{d} = (d_1, \dots, d_m) \in \mathbb{N}^m`$:
   $$\#\big\{(f, s) \in \mathcal{PF}^{\mathrm{map}}_{n,m} : P(\mathbf{d}(f, s))\big\} = n \cdot \#\big\{(T, s) \in \mathcal{PF}^{\mathrm{tree}}_{n,m} : P(\mathbf{d}(T, s))\big\}.$$
   Consequently:
   - The joint distribution of all $m$ individual displacements $`(d_1, \dots, d_m)`$ is **identical** under the uniform distribution on $(n, m)$-mapping parking functions and $(n, m)$-tree parking functions.
   - The total displacement generating polynomials satisfy $`D^{\mathrm{map}}_{n,m}(q) = n \cdot D^{\mathrm{tree}}_{n,m}(q)`$.
   - The total displacement sums satisfy $`D^{\mathrm{map}}_{n,m} = n \cdot D^{\mathrm{tree}}_{n,m}`$.
   - Taking $P \equiv \mathrm{True}$ recovers Lackner & Panholzer's Theorem 4.4 ($`M_{n,m} = n \cdot F_{n,m}`$) via a purely combinatorial proof.

2. **First-Principles Proof via Used-Edge Parking Forest & Pitman's Forest Extension Theorem (Lean 4)**:
   - Every successful parking process $(f, s)$ traverses an acyclic rooted forest $U(f, s)$ of used edges, and modifying $f$ on unused vertices leaves the entire parking outcome and all individual displacements invariant.
   - By Pitman's refining-chain double counting (formalized from first principles in Lean 4), every rooted forest $F$ on $[n]$ with $k \ge 1$ roots extends to $n^k$ mappings and $n^{k-1}$ rooted trees, giving the exact $n$-to-$1$ fiber ratio on every canonical parking forest.

3. **Exact Tree Depth Displacement Formula (Lean 4)**:
   For every rooted tree $T$ of size $n$ and every $(n, m)$-tree parking function $(T, s)$ with parking outcome $`\pi_s`$,
   $$D(T, s) + \sum_{k=1}^m \operatorname{depth}_T(\pi_s(k)) = \sum_{k=1}^m \operatorname{depth}_T(s_k).$$

4. **Exact Closed-Form Total Displacement Sums & $q$-Catalytic EGF**:
   - Proved in Lean 4 for all $n \ge 1$: $`D^{\mathrm{tree}}_{n,0} = D^{\mathrm{tree}}_{n,1} = 0`$, $`D^{\mathrm{tree}}_{n,2} = (n - 1) n^{n - 1}`$, and $`D^{\mathrm{map}}_{n,2} = (n - 1) n^n`$.
   - The trivariate $q$-catalytic EGF $B(z, w, y; q)$ satisfies
     $$y \, B(z, w, y; q) = z \exp\big(w y + B(z, w, q y; q)\big) - z e^{B_0(z, w; q)} (1 - y),$$
     whose $q$-derivative at $q = 1$ yields via the kernel method ($Y = z e^{Y(1 + 2w - w Y)}$) the exact closed-form EGF
     $$D_0(z, w) = \sum_{n \ge 1} \sum_{m=0}^n D^{\mathrm{tree}}_{n,m} \frac{z^n}{n!} \frac{w^m}{m!} = \frac{1 - w Y - \sqrt{1 - 2 w Y}}{(1 - w Y)(1 - Y)},$$
     and by Lagrange inversion the exact closed-form enumeration formula for all $1 \le n$, $2 \le m \le n$:
     $$D^{\mathrm{tree}}_{n,m} = n! \, m! \sum_{r=2}^{m} \frac{a_r \, n^{m - r}}{(m - r)!} \sum_{j=0}^{\min(n - m, m - r)} (-1)^j \binom{m - r}{j} \frac{2^{m - r - j} \, n^{n - m - j}}{(n - m - j)!},$$
     where $`a_r = [x^r]\!\left((1 - 2x) - \frac{(1 - 2x)^{3/2}}{1 - x}\right)`$ ($`a_2 = \frac{1}{2}`$, $`a_3 = 0`$, $`a_r = -\sum_{k=4}^{r} \frac{3 (2k-5)!!}{k!}`$ for $r \ge 4$).

## Files

| File | Description |
| :--- | :--- |
| `lean-toolchain` | Pinned Lean 4 toolchain (`leanprover/lean4:v4.36.0`) |
| `ParkingDisplacement.lean` | Standalone `Init`-only Lean 4 formalization (2,802 lines, zero external imports, standard axioms only) |
| `verify_all.py` | Portable stdlib-only Python verification script (source audit, Lean compilation + axiom check, exhaustive brute-force and $q$-catalytic DP verification) |
| `REPORT.md` | Full technical report with literature audit, theorem inventory, and numerical tables |

## Verification

```bash
python verify_all.py
```

Or compile the Lean 4 proof directly:

```bash
lean ParkingDisplacement.lean
```
