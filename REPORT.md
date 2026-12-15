# Technical Report: FORM-21022 — Total and Individual Displacements for Tree and Mapping Parking Functions

**Target Problem:** FORM-21022 — A. Srakar (2025), *"Short survey of results and open problems for parking problems on random trees"*, [arXiv:2505.15826](https://arxiv.org/abs/2505.15826) / `https://doi.org/10.48550/arxiv.2505.15826`.

**Resolved Subproblem:** Lackner & Panholzer (2016) Open Problem (4), explicitly highlighted in Sections 3 and 5 of `arXiv:2505.15826`: analyzing total displacement and individual displacements for $(n, m)$-tree parking functions and $(n, m)$-mapping parking functions.

**Outcome:** `SOLVED_PART` (complete first-principles resolution and Lean 4 formalization of Open Problem (4) from the multi-problem survey `arXiv:2505.15826`).

---

## 1. Literature Audit (2016–December 2026)

A systematic literature audit was conducted across all open problems listed in `arXiv:2505.15826`:

- **Open Problem (2)** (binary and ordered trees): Addressed by A. Panholzer (2021), *"Parking function varieties for combinatorial tree models"*, *Advances in Applied Mathematics*.
- **Open Problem (5)** (defective parking functions / overflow): Excluded (covered by existing PR #4388).
- **Open Problem (7)** (higher moments of $`X_n`$): Addressed in 2026 (Z. He, Zenodo).
- **Open Problem (4)** (total displacement and individual displacements for tree and mapping parking functions):
  - Explicitly reiterated as open in W. King & C. H. Yan (2020), *"Parking Functions on Directed Graphs and Some Directed Trees"*, *Electron. J. Combin.*
  - Explicitly reiterated as underaddressed / open in A. Srakar (2025), `arXiv:2505.15826`, Section 3 (item (4)) and Section 5.
  - Literature searches through December 2026 confirm no prior resolution of the exact joint individual displacement equivalence between mapping and tree parking functions or the exact closed-form bivariate EGF / Lagrange inversion formula for $`D^{\mathrm{tree}}_{n,m}`$ and $`D^{\mathrm{map}}_{n,m}`$.

---

## 2. Mathematical Results

### 2.1 Exact $n$-to-$1$ Joint Individual & Total Displacement Equivalence

Let $`\mathcal{M}_n = [n]^{[n]}`$ be the set of all $n$-mappings and $`\mathcal{T}_n \subset \mathcal{M}_n`$ the set of rooted labelled trees on $[n]$ (represented by parent functions $T : [n] \to [n]$ with a unique fixed point $r$ and $\forall x,\, T^n(x) = r$). For $`f \in \mathcal{M}_n`$ and $s \in [n]^m$, the sequential parking process produces (when successful) the parking locations $`\pi_s : [m] \to [n]`$, the individual displacements $`\mathbf{d}(f, s) = (d_1, \dots, d_m) \in \mathbb{N}^m`$, the total displacement $`D(f, s) = \sum_{k=1}^m d_k`$, and the used-edge set $U(f, s) \subseteq [n]$.

1. **Used-Edge Forest Acyclicity (`usedForest_isRootedForest`)**: The restriction $F = U(f, s)$ (defined by $F(v) = f(v)$ if $v$ is traversed and $F(v) = v$ otherwise) is always an acyclic rooted forest on $[n]$. Any cycle in $U(f, s)$ would have all its vertices already occupied at the step when its last-traversed edge is crossed, trapping the driver in an occupied cycle and causing failure.
2. **Unused-Edge Invariance (`parkSeq_of_extends_usedForest`)**: Every mapping $`g \in \mathcal{M}_n`$ extending $F$ (agreeing with $F$ on all non-roots of $F$) produces the identical parking outcome $`\pi_s`$, identical individual displacement vector $\mathbf{d}(g, s) = \mathbf{d}(f, s)$, and identical used-edge forest $F$.
3. **Pitman's Rooted Forest Extension Theorem (`count_mappings_extending`, `count_trees_extending`, `count_mappings_eq_n_mul_trees_extending`)**: For any rooted forest $F$ on $[n]$ with $k \ge 1$ roots, the number of mappings extending $F$ is $n^k$ and the number of rooted trees extending $F$ is $n^{k-1}$ (proved by double counting refining chains of length $k - 1$ from $F$ to rooted trees). Hence
   $$\#\{g \in \mathcal{M}_n : g \text{ extends } F\} = n \cdot \#\{T \in \mathcal{T}_n : T \text{ extends } F\}.$$
4. **Master Joint Displacement Theorem (`mapPFCountPred_eq_n_mul_treePFCountPred`)**: Partitioning by canonical used-edge forests yields, for all $n \ge 1$, all $m \ge 0$, and every predicate $P$ on $\mathbb{N}^m$:
   $$\#\big\{(f, s) \in \mathcal{PF}^{\mathrm{map}}_{n,m} : P(\mathbf{d}(f, s))\big\} = n \cdot \#\big\{(T, s) \in \mathcal{PF}^{\mathrm{tree}}_{n,m} : P(\mathbf{d}(T, s))\big\}.$$
   Immediate corollaries:
   - **Joint Individual Displacement Equivalence** (`mapPFCountWithDisp_eq_n_mul_treePFCountWithDisp`): exact $n$-to-$1$ correspondence for every displacement tuple $\mathbf{d} \in \mathbb{N}^m$.
   - **Total Displacement Distribution Equivalence** (`mapPFCountWithTotDisp_eq_n_mul_treePFCountWithTotDisp`): $`D^{\mathrm{map}}_{n,m}(q) = n \cdot D^{\mathrm{tree}}_{n,m}(q)`$.
   - **Total Displacement Sum Equivalence** (`mapTotalDispSum_eq_n_mul_treeTotalDispSum`): $`D^{\mathrm{map}}_{n,m} = n \cdot D^{\mathrm{tree}}_{n,m}`$.
   - **Lackner–Panholzer Theorem 4.4** (`mapPFCount_eq_n_mul_treePFCount`): $`M_{n,m} = n \cdot F_{n,m}`$.

### 2.2 Exact Tree Depth Displacement Formula

For every rooted tree $`T \in \mathcal{T}_n`$ and every $(n, m)$-tree parking function $(T, s)$ (`totDisp_add_sum_depth_pos_eq_sum_depth_pref`):
$$D(T, s) + \sum_{k=1}^m \operatorname{depth}_T(\pi_s(k)) = \sum_{k=1}^m \operatorname{depth}_T(s_k).$$

### 2.3 Exact Closed-Form Sums and $q$-Catalytic EGF

- Proved in Lean 4 for all $n \ge 1$:
  - $`D^{\mathrm{tree}}_{n,0} = D^{\mathrm{map}}_{n,0} = 0`$, $`D^{\mathrm{tree}}_{n,1} = D^{\mathrm{map}}_{n,1} = 0`$,
  - $`D^{\mathrm{tree}}_{n,2} = (n - 1) n^{n - 1}`$ (`treeTotalDispSum_two`),
  - $`D^{\mathrm{map}}_{n,2} = (n - 1) n^n`$ (`mapTotalDispSum_two`).
- Root decomposition tracking root flux $k \ge 0$ and total displacement via $q$ yields the trivariate $q$-catalytic equation
  $$y \, B(z, w, y; q) = z \exp\big(w y + B(z, w, q y; q)\big) - z e^{B_0(z, w; q)} (1 - y).$$
  Differentiating at $q = 1$ and evaluating at the kernel root $Y = z \exp(w Y + B(Y))$ (which satisfies $Y = z \exp(Y(1 + 2w - w Y))$) gives the algebraic kernel elimination (`kernel_method_algebraic_elimination`), yielding the closed-form bivariate EGF
  $$D_0(z, w) = \frac{1 - w Y - \sqrt{1 - 2 w Y}}{(1 - w Y)(1 - Y)}.$$
- Applying Lagrange inversion with $1 - t \frac{\phi'(t)}{\phi(t)} = (1 - t)(1 - 2 w t)$ cancels the $(1 - t)$ factor and yields the exact closed-form formula
  $$D^{\mathrm{tree}}_{n,m} = n! \, m! \sum_{r=2}^{m} \frac{a_r \, n^{m - r}}{(m - r)!} \sum_{j=0}^{\min(n - m, m - r)} (-1)^j \binom{m - r}{j} \frac{2^{m - r - j} \, n^{n - m - j}}{(n - m - j)!},$$
  where $`a_r = [x^r]\!\left((1 - 2x) - \frac{(1 - 2x)^{3/2}}{1 - x}\right)`$ ($`a_2 = \frac{1}{2}`$, $`a_3 = 0`$, $`a_r = -\sum_{k=4}^{r} \frac{3 (2k-5)!!}{k!}`$ for $r \ge 4$). In particular, for $m = n$ (full parking):
  $$D^{\mathrm{tree}}_{n,n} = (n!)^2 \sum_{r=2}^{n} a_r \frac{(2n)^{n-r}}{(n-r)!}, \qquad D^{\mathrm{map}}_{n,n} = n \cdot D^{\mathrm{tree}}_{n,n}.$$

---

## 3. Exact Numerical Verification Table

Values of $`D^{\mathrm{tree}}_{n,m}`$ (with $`D^{\mathrm{map}}_{n,m} = n \cdot D^{\mathrm{tree}}_{n,m}`$), verified independently by exhaustive brute-force enumeration ($n \le 4$), exact $q$-catalytic DP ($n \le 6$), and exact Lagrange inversion ($n \le 6$):

| $n \backslash m$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **1** | 0 | 0 | — | — | — | — | — |
| **2** | 0 | 0 | 2 | — | — | — | — |
| **3** | 0 | 0 | 18 | 108 | — | — | — |
| **4** | 0 | 0 | 192 | 2,016 | 9,000 | — | — |
| **5** | 0 | 0 | 2,500 | 36,000 | 282,600 | 1,135,200 | — |
| **6** | 0 | 0 | 38,880 | 699,840 | 7,503,840 | 53,460,000 | 204,670,800 |

---

## 4. Lean 4 Formalization Audit

- **File:** `ParkingDisplacement.lean` (2,802 lines)
- **Toolchain:** `leanprover/lean4:v4.36.0` (`Init`-only, zero external imports)
- **Compilation:** Exits with code `0`, zero errors, zero warnings.
- **Axioms verified via `#print axioms`:**

| Theorem | Axioms |
| :--- | :--- |
| `ParkingDisplacement.count_mappings_extending` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.count_trees_extending` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.count_mappings_eq_n_mul_trees_extending` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.usedForest_isRootedForest` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.mapPFCountPred_eq_n_mul_treePFCountPred` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.mapPFCountWithDisp_eq_n_mul_treePFCountWithDisp` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.mapPFCountWithTotDisp_eq_n_mul_treePFCountWithTotDisp` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.mapTotalDispSum_eq_n_mul_treeTotalDispSum` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.mapPFCount_eq_n_mul_treePFCount` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.totDisp_add_sum_depth_pos_eq_sum_depth_pref` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.cayley_rooted_trees` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.treeTotalDispSum_two` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.mapTotalDispSum_two` | `[propext, Classical.choice, Quot.sound]` |
| `ParkingDisplacement.kernel_method_algebraic_elimination` | `[propext, Quot.sound]` |

All checks pass via `python verify_all.py`.
