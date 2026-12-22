# Certified Upper Bound on Klarner's Constant: `lambda <= 42931/10000` (4.2931)

## Result

This contribution certifies the enclosure

$$\lambda \in \left[4,\; \frac{42931}{10000}\right] = [4,\; 4.2931]$$

for Klarner's constant $\lambda = \lim_{n\to\infty} A(n)^{1/n}$, the exponential growth constant of fixed polyominoes on $\mathbb{Z}^2$.

- **Lower endpoint (`4`):** Refereed bound $\lambda > 4.00253 > 4$ (Barequet, Rote and Shalah, ESA 2015 / Commun. ACM 2016).
- **Upper endpoint (`42931/10000 = 4.2931`):** Certified by the embedded exact rational supersolution in `run.py`, strictly improving upon both the refereed bound `4.5252` (Barequet and Shalah 2022) and the prior unrefereed record `4.29569` (BakeLab/Epi-results, 1,186 patterns).

## Method

We use the convolutional recurrence framework of Bui (*A convolutional approach to bounding the number of polyominoes*, arXiv:2511.00461), extended as in BakeLab/Epi-results (`mathematics/klarner/certificate.json.gz`, commit `97fa6a420f417458e11723c8bceb70f1529e447a`):

- Each pattern $T = (O, F)$ consists of finite disjoint subsets of occupied cells $O \subset \mathbb{Z}^2$ ($O \neq \emptyset$) and forbidden cells $F \subset \mathbb{Z}^2$.
- For a fixed $\zeta = 10000/42931 > 0$, define the generating weight $w_T(P) = \zeta^{|P|}$ over all finite edge-connected polyominoes $P$ satisfying $O \subseteq P$ and $P \cap F = \emptyset$. Let $W_T = \sum_P w_T(P)$ and $W_T^{(N)}$ be the sum restricted to $|P| \le N$.
- Five sound rules bound $W_T^{(N)}$:
  1. **`closed`**: If $O$ is edge-connected and every 4-neighbor of $O$ lies in $O \cup F$, then the only valid polyomino is $P = O$, contributing exactly $\zeta^{|O|}$.
  2. **`split` at $c \notin O \cup F$**: Partitions valid polyominoes into $P \not\ni c$ (adding $c$ to $F$) and $P \ni c$ (adding $c$ to $O$), summing their bounds.
  3. **`peel` block $B \subseteq O$**: If all 4-neighbors of $B$ lie in $O \cup F$ and $O \setminus B \neq \emptyset$, then $B$ can be removed, scaling weight by $\zeta^{|B|}$ and reducing max size from $N$ to $N - |B|$.
  4. **`relax` to $U = (O_U, F_U)$**: If some $D_4$ lattice symmetry $s$ and translation $t$ satisfy $s(O_U) + t = O$ and $s(F_U) + t \subseteq F$, every valid polyomino for $(O, F)$ is also valid for $(O_U, F_U)$ (up to symmetry/translation), so $W_{(O,F)}^{(N)} \le W_U^{(N)}$.
  5. **`cut` into $k \ge 2$ groups**: Given a closed block $B \subseteq O$ (possibly empty) and a partition of $O \setminus B$ into $k$ non-empty edge-connected components $G_1, \dots, G_k$, every open cell assigned to a unique group $G_i$ must be 4-adjacent to $G_i$. Restricting each component $i$ to $G_i$ with forbidden set $F \cup B \cup \bigcup_{j \neq i} G_j \cup \{c : \text{assign}(c) \neq i\}$ yields an injective decomposition of valid polyominoes into $k$ sub-polyominoes of strictly smaller size ($\le N - 1$), giving a product bound $\zeta^{|B|} \prod_{i=1}^k c_{\text{part}_i}$.

### Construction of the Improved Certificate

Starting from BakeLab/Epi-results' 1,186-pattern certificate (`lambda <= 4.29569`), we ran 8 rounds of **adjoint-guided lifted derivation-tree expansion**:
1. Compute the left adjoint sensitivity $w$ of the goal pattern `T032` at the current solution.
2. Rank `relax` and `cut` leaves that drop forbidden cells by their adjoint impact.
3. Lift the target pattern's derivation tree onto the tighter `(O, F)` pattern via its $D_4$ embedding, collapsing any `split` on an already-forbidden cell to its `empty` branch and retargeting child leaves to strictly tighter matching patterns.
4. Keep only patterns whose lifted RHS is strictly smaller than the best existing match, and retarget existing `cut` parts and DAG-safe `relax` leaves.

Over 8 rounds, the system grew from 1,186 to **3,186 pattern types** (**65,502 decomposition steps**: 27,546 `split`, 17,230 `cut`, 12,585 `relax`, 7,224 `peel`, 917 `closed`; 30,732 leaf terms), lowering the critical $\lambda$ monotonically from `4.29569` to `~4.29308`.

## Soundness and Error Analysis

`run.py` contains **no floating-point arithmetic** in its verification path; every check uses exact Python `fractions.Fraction`:

1. **Goal coverage**: `T032` has $O = \{(0,0)\}$ and $F = \{(-1,-1), (-1,0), (-1,1), (0,-1)\}$, covering every fixed polyomino translated so its lexicographically minimum cell is $(0,0)$.
2. **Acyclicity (induction validity)**: `check_zero_drop_dag` uses Kahn's algorithm to confirm the graph of zero-drop `relax` edges (those not preceded by `peel` or `cut`) is strictly acyclic. Since `peel` and `cut` strictly decrease polyomino size $N$, strong induction on $(N, \text{topological order})$ proves $W_T^{(N)} \le c_T$ for all $N \ge 1$ and all patterns $T$.
3. **Exact inequalities**: For every pattern $T$, the exact rational RHS of its derivation tree satisfies $\text{RHS}(T) \le c_T$ in `Fraction` arithmetic (0 failures across all 3,186 patterns).
4. **Conclusion**: Since $W_{\text{T032}}^{(N)} = \sum_{n=1}^N A(n) \zeta^n \le c_{\text{T032}} = 149191260038601/100000000000000$ for all $N$, the series converges at $\zeta = 10000/42931$, hence $\lambda = \lim_{n\to\infty} A(n)^{1/n} \le 1/\zeta = 42931/10000 = 4.2931$.

No rounding error is possible in the verification step. The embedded lzma+base64 certificate has SHA-256 `b673c2fbf2c79e8eeb059f6c7b305bd5636e4525819f346b5a667694d707475d` (238,020 bytes compressed).

## References

- Vuong Bui, *A convolutional approach to bounding the number of polyominoes*, arXiv:2511.00461 (2025/2026).
- BakeLab/Epi-results, `mathematics/klarner/certificate.json.gz` (commit `97fa6a420f417458e11723c8bceb70f1529e447a`).
- Gill Barequet, Günter Rote, Mira Shalah, *λ > 4*, Commun. ACM 59(7) (2016) 88–95.
