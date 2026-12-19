# Current evidence snapshot

**Snapshot date: 19 December 2026.** Sections 10 to 13 record the latest source state and supersede older pins and open items where they differ. This file is the authoritative current status of the research strands represented in this synthesis archive. The repository title names a research programme; it is not a claim that a universal theory or a cross-model theorem has been completed.

## 1. Pinned source projects

| Workstream | Exact source revision | Verification boundary |
|---|---|---|
| SU(2)-connected Sierpiński-gasket and simplex operators | Exact-certificate source: [Evgeny-Theorem @ 4ccfae17](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f); Lean build pin: [Evgeny-Theorem @ f3f0442](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/f3f0442c2070d938d72a7487260d1a50784ab687) | Lean 4.33.1 / Mathlib 4.33.1. The pinned Lean build passed in [run 49933490896](https://github.com/RFT-SIRM/Evgeny-Theorem/actions/runs/49933490896); the separate Tests workflow passed in [run 49933490501](https://github.com/RFT-SIRM/Evgeny-Theorem/actions/runs/49933490501). The six operator-definition files used by the external certificates remain unchanged at the later build pin. |
| Signed-Z2-flux spectral decimation | [Phi-Genesis @ 4f4226e](https://github.com/RFT-SIRM/Phi-Genesis/commit/4f4226e9eb967bf6e95381c049f10ce1f65d0a7d) | Pinned source for the least-eigenvalue identification, convergence, and quadratic root-shift limit. This synthesis repository does not build Phi-Genesis. The results concern its internally defined graph matrices and do not establish equivalence to the external SU(2) operator model. |
| Exact scalar-invariant limit | [RFT-Cosmology-Genesis @ 2a7782a8](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/commit/2a7782a8a56181313808019202089f167cf09cc2) | Merged PR #3; post-merge Lean build [run 38904548580](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/actions/runs/38904548580). This is a distinct theorem about a separately defined scalar formula. |
| Field theory on the programme's gasket graphs | [General-Field-Theory mathematical snapshot @ 40fe4fe](https://github.com/RFT-SIRM/General-Field-Theory/commit/40fe4fe048e0a4a552f8d412499c9464f58def3b); status documentation @ [8e683fd](https://github.com/RFT-SIRM/General-Field-Theory/commit/8e683fd4ab9c6dd38b7e4307df8e30e9e11046f8) | Written proofs and exact external finite certificates; no proof-assistant formalization. The certified closed forms and negativity cover orders 4 to 20; the remaining higher-order structure is open. The later upstream commit changes citation/README/roadmap documentation only. |

The synthesis Lean workflow checks out the pinned Evgeny-Theorem source and runs its library build. It does not compile Phi-Genesis, RFT-Cosmology-Genesis, or General-Field-Theory as part of the same Lean package.

**Pin check, 18 November 2026.** The three source projects have moved since the pins above, but their Lean sources have not. Comparing each pin with the current `main` shows: Evgeny-Theorem at `35dcd3e` differs from `4ccfae17` only in two documentation files (no `.lean`, `lakefile`, `lean-toolchain` or `lake-manifest.json` change); Phi-Genesis at `b8fa4a1` has no `.lean`, `lakefile.lean`, `lean-toolchain` or `lake-manifest.json` change since `a80cc8a0` (documentation, workflows and numerical records only); RFT-Cosmology-Genesis at `86be521` has no change under `formalization/` since `2a7782a8` (documentation, Python diagnostics and Planck/CAMB records only). The pins therefore still identify the Lean source state of each theorem. They were not moved, because a newer pin would assert a Lean build of a revision that this archive's workflow has not built.

**Lean build pin update, 27 November 2026.** The Lean workflow now builds [Evgeny-Theorem @ f2d0669](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/f2d0669066e45e0bf8525bd0b4caf27177986805) (merge of upstream PR #20), the first revision that contains the Lean proof of the H12 recurrence. The exact external certificates in this archive were computed at 4ccfae17 and are unchanged: the six source files that define the graph, orientation, faces, operator and SU(2) rotations (`Graph/Sierpinski.lean`, `Orientation.lean`, `Graph/Faces.lean`, `Operator.lean`, `OpSplit1.lean`, `SU2.lean`) are byte-identical at 4ccfae17, at f2d0669 and at upstream `main` 46dcd2b (checked with `git diff` on 27 November 2026). The added upstream files are new modules and extensions of the gluing files; no definition used by the certificates changed.

## 2. SU(2) trace-moment results

The authoritative definitions of the graph, operators, edge connections, orientations, and trace defects are in the pinned Evgeny-Theorem source. The declarations below are source Lean declarations; this archive records their scope rather than duplicating their proofs.

| Moment | Lean-checked result | Remaining boundary |
|---|---|---|
| H4 | traceDefect_closed: all-angle identity \(\Delta_m(H^4,\theta)=-16(3^{m-1}+1)\sin^2(\theta/2)\), for every \(m\ge1\). | No remaining gap for this stated theorem. |
| H6 | defectO6_num_growth_recurrence and defectO6_num_affine_growth: all-angle recurrence and affine form for every \(m\ge3\). The exact residual is defectO6_num_residual_constant. | The finite \(2\to3\) transition is supplied by exact Gaussian-integer polynomial arithmetic in computational/p6_level3_orientation_certificate.py. It is an exact external certificate, not a Lean-kernel theorem. Combining it with the Lean recurrence gives the all-angle formula from \(m\ge2\). |
| H8 | defectO8_succ_num_level4_constant_boundary and defectO8_num_affine_closed_form_from_level3: all-angle recurrence and affine form from \(m\ge3\). The exact residual is defectO8_num_residual_constant. | The finite \(2\to3\) transition is supplied by the exact sparse-polynomial certificate computational/p8_base_certificate.py. This certificate is not yet a Lean-kernel theorem. |
| H10 | H10TransportAll_proved establishes radius-four glued-state diagonal transport through degree 9 for both axis configurations, for all \(m\ge4\). defectO10_succ_num_level5_constant_boundary_unconditional proves the recurrence for \(m\ge4\); defectO10_num_affine_closed_form_from_level5_unconditional proves the affine form for \(m\ge5\). | The level-five recurrence constant is \(C_{10}^{(5)}=D_6-3D_5\). A direct C++ mirror of the pinned graph/operator definitions reconstructs the level-five/six trace polynomials over three primes; signed coefficient-wise CRT recovers the exact polynomial. This is an exact external certificate, not a Lean-kernel coefficient theorem. | Lean-kernel formalization of the finite coefficient expansion, if a maintainable proof is feasible. |

### H10 level-five correction — exact source-reconstructed coefficient

The pinned Lean recurrence gives the level-five constant as \(C_{10}^{(5)}=D_6-3D_5\). The executable source mirror follows the pinned graph recursion, vertex ordering, face/flux indexing, orientation-dependent matrix entries, and the three Pauli-axis SU(2) rotations. It computes the sparse length-ten trace expansion for levels 5 and 6 modulo the primes 10000453, 20000569, and 30000769. With maximum row coefficient \(\ell^1\)-norm 10, the signed coefficient bound is 87,720,000,000,000; the CRT modulus product is 6,000,596,319,075,658,215,133, exceeding twice that bound. Therefore every recovered integer coefficient is unique. The resulting polynomial and Fourier expression are recorded in the H10 report and machine-readable certificate. The all-angle identity between the Lean recurrence constant and \(D_6-3D_5\) is Lean-checked; the finite coefficient expansion itself is an exact external CRT certificate, not a Lean-kernel theorem.

### Source map

- H6/H8 recurrence and affine-form proofs: [FinalTilde.lean](https://github.com/RFT-SIRM/Evgeny-Theorem/blob/4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f/formalization/EvgenyTheorem/FinalTilde.lean).
- Tenth-moment gluing: [GlueTrace10.lean](https://github.com/RFT-SIRM/Evgeny-Theorem/blob/4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f/formalization/EvgenyTheorem/GlueTrace10.lean).
- Glued-row transport: [GlueRows10.lean](https://github.com/RFT-SIRM/Evgeny-Theorem/blob/4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f/formalization/EvgenyTheorem/GlueRows10.lean).
- Orientation/level recurrence: [FinalOrient10.lean](https://github.com/RFT-SIRM/Evgeny-Theorem/blob/4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f/formalization/EvgenyTheorem/FinalOrient10.lean).
- Unconditional H10 transport and affine form: [FinalClosed10.lean](https://github.com/RFT-SIRM/Evgeny-Theorem/blob/4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f/formalization/EvgenyTheorem/FinalClosed10.lean).
- Corner order/orientation support: [CornerLocality.lean](https://github.com/RFT-SIRM/Evgeny-Theorem/blob/4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f/formalization/EvgenyTheorem/CornerLocality.lean).

The finite H6/H8 certificates are maintained in the pinned Evgeny-Theorem source, not in this synthesis repository. [Evgeny-Theorem PR #11](https://github.com/RFT-SIRM/Evgeny-Theorem/pull/11) is closed without merge; its work was superseded by the later source state. An exact external certificate must not be described as a Lean-kernel theorem.

## 3. Signed-Z2-flux spectral-decimation results

This is a distinct operator family; these claims do not prove an SU(2) trace-moment identity.

- The graph-matrix/Schur-boundary and corner-response construction is represented by merged Schur bridge and response PRs #21–#26.
- PR #27 proves strict positivity of the relevant Schur pivots in the bootstrap window.
- PR #28 proves shifted quadratic-form bounds for levels at least 6.
- PR #29 proves uniqueness of the A1 root in the bootstrap window and convergence of selected roots as Rayleigh minima of the shifted quadratic form.

Later merged work identifies the selected root with the least eigenvalue and proves the quadratic root-shift law (section 11). An explicit closed form and the small levels \(N<6\) remain open. Gate A's complete exceptional-set criterion remains open; the mass-index fit is not an established predictive law.

## 4. Separate scalar-invariant theorem

The page [exact_invariant_limit.md](theorems/exact_invariant_limit.md) records the exact limit and finite-level remainder for the scalar invariant defined in RFT-Cosmology-Genesis. It does not establish a physical cosmological law or a bridge to either operator family.

## 5. Remaining mathematical tasks

1. Formalize the exact finite \(2\to3\) H6 and H8 transition certificates in Lean, if a maintainable kernel-level proof is feasible.
2. Formalize the exact finite H10 coefficient reconstruction in Lean, if a maintainable kernel-level proof is feasible; the source-reconstructed modular/CRT certificate is already complete.
3. Extend the H6 path-class cancellation result beyond the finite first-level calculation.
4. Complete Phi-Genesis Gate A and the full exceptional-set criterion.
5. Give an effective finite-index error bound and an explicit characterization of the limiting constant in Phi-Genesis.
6. Prove a precise bridge between the SU(2)-connected operators and signed-Z2-flux Laplacians, if such a bridge exists.

## 6. Evidence policy

- **LEAN-CHECKED:** the proposition compiles in the pinned Lean/Mathlib environment under its stated hypotheses.
- **EXACT EXTERNAL CERTIFICATE:** a finite algebraic identity is verified by exact reproducible code but is not checked by Lean's kernel.
- **NUMERICAL HOLDOUT:** a finite computation tests a prediction; it is not an all-level proof.
- **OPEN:** no sufficient proof/certificate is recorded.

A green CI run validates only the assertions exercised by that workflow. It does not turn an external certificate into a Lean theorem, upgrade a quadratic-form result to an operator eigenvalue theorem, or prove equivalence of distinct operator models.

## 7. Merge criterion

The evidence snapshot is tied to the exact source pins above. The synthesis integration PR #5 has already been merged; its documentation/reference audit, exact modular certificate, and pinned Lean build passed on the merged commit. This documentation update does not modify any upstream source project.
## 8. H12 finite transition-residual certificate (23 November 2026)

An exact external CRT computation reconstructs the degree-12 trace-defect residuals C12^(m)=D_(m+1)^(12)-3D_m^(12) for m=3,4,5,6,7 from the pinned Evgeny-Theorem graph, orientation, flux, and SU(2) operator definitions at source commit 4ccfae17. The five canonical integer polynomials agree exactly: C12^(3)=C12^(4)=C12^(5)=C12^(6)=C12^(7). The computation uses primes 10000453, 20000569, and 30000769. The CRT modulus product exceeds twice the canonical-coefficient bound, including the factor 64 needed for the identity c^2=1-s^2. See [the H12 report](computational/H12_FINITE_RESIDUAL_2026-11-23.md) and [the machine-readable certificate](computational/data/h12_residual_certificate.json).

Scope boundary: this establishes equality only for the five computed finite transitions. It does not prove the H12 recurrence for all graph levels and is not a Lean-kernel theorem. The exact 12th-power word inventory and corner-distance cutoff are now recorded in [the boundary-word expansion](computational/H12_BOUNDARY_WORD_EXPANSION_2026-11-23.md). The graph-specific contraction against the exact boundary matrix, uniform radius-five corner transport, and Lean formalization remain open. *(Update, 27 November 2026: the all-level recurrence is now Lean-checked upstream; see section 9. The statement above is kept as the record of 23 November.)*

## H12 degree-12 boundary contraction — 23 November 2026

The degree-12 ordered-word trace expansion has been reduced exactly, under the glued-boundary pairing and short-distance hypotheses, to diagonal spatial corner blocks with full 2×2 spin-matrix order preserved. Of 2,048 compositions, all 1,024 odd-r strata vanish and all 1,024 even-r strata reduce to boundary products; the 48 compositions containing an exponent ≥8 at level 3 require no genuine off-diagonal corner contribution. A radius-five self-similarity argument gives the paper-level locality needed for powers through 11; finite directed-label audits cover all three corners at levels 3–10, and a sparse diagnostic checks diagonal blocks through power 11 at levels 3–6. These computational audits are not Lean proofs. The all-level copy-transfer synthesis and Lean proof of the H12 recurrence remain open. *(Superseded for the recurrence itself on 27 November 2026; see section 9.)* See [the full report](computational/H12_BOUNDARY_DIAGONAL_CONTRACTION_2026-11-23.md).

## 9. H12 Lean recurrence and explicit polynomial (27 November 2026)

At the pinned Lean build ([Evgeny-Theorem @ f2d0669](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/f2d0669066e45e0bf8525bd0b4caf27177986805); Lean 4.33.1 / Mathlib 4.33.1), `FinalClosed12.lean` contains, for every real $\theta$:

- `defectO12_succ_num_level3_constant_boundary`: $D_{m+1}^{(12)}=3D_m^{(12)}+C_{12}$ for every real $\theta$ and every $m\ge3$;
- `defectO12_num_finite_base_bridge_level3`: the finite bridge $D_4^{(12)}=3D_3^{(12)}+C_{12}$;
- `defectO12_num_affine_closed_form_from_level3_unconditional`: $D_{n+3}^{(12)}=3^n(D_3^{(12)}+C_{12}/2)-C_{12}/2$ for every $n\ge0$.

Here $C_{12}$ is `defectO12_num_residual_constant`, an exact finite trace expression in Lean, and $D_3^{(12)}$ is the level-three trace defect. `#print axioms` on the final theorem reports: `Classical.choice`, `Quot.sound`, `propext`. This resolves the Lean-recurrence part of OP-8: the recurrence holds for all levels $m\ge3$ with explicit starting index 3.

Later upstream commits (through `main` 46dcd2b) record the explicit forms $D_3^{(12)}=32s^2Q_3(c,s)$, $C_{12}=-64s^2Q_{12}(c,s)$ and $D_m^{(12)}=32s^2\big(3^{m-3}(Q_3-Q_{12})+Q_{12}\big)$ for $m\ge3$ ($c=\cos(\theta/2)$, $s=\sin(\theta/2)$), with $Q_3$ and $Q_{12}$ listed in upstream `docs/HIGHER_MOMENTS.md`. Upstream, these two finite identities are exact integer-arithmetic certificates, checked by its Python tests; they are not Lean-kernel theorems.

**Cross-check in this archive.** [`computational/h12_explicit_formula_crosscheck.py`](computational/h12_explicit_formula_crosscheck.py) compares those explicit forms with the CRT certificate [`h12_residual_certificate.json`](computational/data/h12_residual_certificate.json), which comes from a separate implementation of the pinned graph and operator definitions. It checks, in exact arithmetic: (1) the circle reduction $c^2\mapsto1-s^2$ of $-64s^2Q_{12}$ equals the certificate's 13-term reduced polynomial exactly; (2) $-64\,Q_{12}(0,1)=-634{,}073{,}536$ equals the certified residual at $\theta=\pi$ for $m=3,\ldots,7$; (3) the closed form $D_m^{(12)}(\pi)=-18{,}343{,}742{,}592\cdot3^{m-3}+317{,}036{,}768$ equals the certified $D_m(\pi)$ for $m=3,\ldots,8$. The unit test `computational/test_h12_explicit_formula_crosscheck.py` runs these checks in the modular-certificate workflow. The full polynomial $D_3=32s^2Q_3$ is confirmed here only at $\theta=\pi$.

**Boundary.** Lean-checked: the recurrence and affine closed form for $m\ge3$, with $D_3$ and $C_{12}$ kept as exact finite trace expressions. Exact external certificates, not Lean-kernel theorems: the identification of $D_3$ and $C_{12}$ with the explicit polynomials above. The H12 boundary-word contraction of 23 November remains the paper-level account of the corner-transport argument; the Lean proof is the upstream one named above.

## 10. Higher dimensions (17 December 2026)

The Lean build pin is now [Evgeny-Theorem @ f3f0442](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/f3f0442c2070d938d72a7487260d1a50784ab687). The six operator-definition files behind the exact certificates are unchanged since `4ccfae17`.

For every $d\ge2$, $m\ge1$ and real $\theta$, on the Sierpiński simplex graph $SG_d(m)$ with one rotation about $X$, $Y$ or $Z$ (cell index modulo three) on the first edge of each cell, oriented by the vertex order of the cell,

$$
\mathrm{Tr}\,H^4-\mathrm{Tr}\,H_{\mathrm C}^4=-16\,(N_{\mathrm{diff}}(d)-1)\,(d+1)^{m-1}\sin^2(\theta/2),
$$

where $N_{\mathrm{diff}}(d)$ counts the pairs of cells of one block with different axes. Lean names: `trace_defect_sg_xyz_of_axes`, `trace_defect_sg_ne_zero_of_axes`, `pairCount_eq_two_mul_nDiff_sub_one`. The orientation differs from that of the gasket theorem, so at $d=2$ the two formulas agree only at $m=1$. The agreement of the Lean coordinate model with the Python graph builder is checked by tests, not in Lean.

## 11. Phi-Genesis: quadratic root-shift law (17 December 2026)

Source: [Phi-Genesis @ 4f4226e](https://github.com/RFT-SIRM/Phi-Genesis/commit/4f4226e9eb967bf6e95381c049f10ce1f65d0a7d). This archive does not build Phi-Genesis.

With $\lambda_n$ the selected $A_1$ root at level $6+n$, $\delta_n=\lambda_{n+1}-\lambda_n$, $\lambda_\infty$ its limit and $A_\infty$ the limiting diagonal derivative, Lean proves

$$
\lim_{n\to\infty}\frac{\delta_{n+1}}{\delta_n^2}=-\frac{A_\infty}{2\lambda_\infty}
$$

(`schurBootstrapA1AtLevel_rootSequence_quadratic_shift_tendsto`). Still open: an effective finite-index error bound for this ratio, a sharper enclosure or explicit characterization of $\lambda_\infty$, the Gate A exceptional set, and the identification with the external $\theta=2\pi$ operator.

## 12. Radion / Wilson-line sector (17 December 2026)

Source: [RFT-Cosmology-Genesis @ f70cd8a](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/commit/f70cd8a1104262fac74bba8ccb20fd9e5595e6b5).

A finite, classical numerical study of the homogeneous radion / Wilson-line system gives a **negative result**: without an external fluid, the tested initial data give no radiation-like phase. Of 180 trajectories, 168 turn into contraction and the 12 symmetric ones keep expanding for the whole budget of 8 e-folds ([closing report](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/blob/f70cd8a1104262fac74bba8ccb20fd9e5595e6b5/research/ISSUE11_CLOSING_REPORT_2026-12-17.md)). This is not a Lean theorem, not a proof of global behaviour and not an observational statement. A radiation sector derived from the five-dimensional action remains open ([Issue #27](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/issues/27)).

## 13. Field theory on the programme's graphs (19 December 2026)

Mathematical source snapshot: [General-Field-Theory @ 40fe4fe](https://github.com/RFT-SIRM/General-Field-Theory/commit/40fe4fe048e0a4a552f8d412499c9464f58def3b). Its later status-documentation update is [@ 8e683fd](https://github.com/RFT-SIRM/General-Field-Theory/commit/8e683fd4ab9c6dd38b7e4307df8e30e9e11046f8); that commit changes only citation metadata, README and roadmap. The mathematical results below are written proofs and exact finite certificates, not Lean proofs.

For the Part I operator H = D − A, with D the degree matrix and unit-norm edge matrices, H is positive semidefinite, and for a mass μ above the norm bound the effective action log det(H + μ) differs between the non-commuting connection and its control by a series in the trace defects Δ_k = Tr H^k − Tr H_C^k.

- Δ₁ = Δ₂ = 0 for every graph, and Δ₃ reduces to triangle holonomies (LOW_ORDER_DEFECTS.md, Theorem 1).
- Every triangle of the gasket graph contains exactly one flux edge, for every level, so Δ₃ = 0 at every level (Theorem 3 there). The proof uses that the flux edges are the horizontal edges and that every triangle has one edge in each of the three directions.
- For every order k and every angle, Δ_k(m + 1) = 3Δ_k(m) + C_k(θ) for all m ≥ m₁(k) = min{m : 2^m > 2⌊k/2⌋} (LEVEL_RECURRENCE.md, Theorem 4). The proof combines locality of the diagonal blocks of H^k, the decomposition of the level m + 1 graph into three copies of the level m graph, and stability of the corner regions. One flux edge of the third copy has the opposite orientation because of the vertex numbering; this is handled in the proof.
- Consequently the normalized limits I_k exist for every k, and for μ above the norm bound the normalized effective action has a limit given by the series of the I_k.
- For k = 4, …, 20 an exact computation of Δ_k(m) as a polynomial in sin(θ/2) and cos(θ/2) for levels 1 to 6 (integer arithmetic modulo primes, Chinese remainder theorem, rational solve from more points than unknowns; `computational/certify_closed_forms.py`) gives the sharp starting levels of the recurrence, the constants C_k and closed forms of I_k. These are exact external certificates combined with the recurrence theorem; they are not Lean-checked. The forms for k = 5, …, 8 confirm earlier fits term by term; those for k = 9, …, 20 are new. The sharp starting levels are 1 for k = 4, 5, 2 for k = 6, …, 10, 3 for k = 11, …, 18 and 4 for k = 19, 20 (jumps at k = 6, 11 and 19). A term odd in sin(θ/2) first appears in I_7.
- Δ_k(m) < 0 for k = 4, …, 20, every m ≥ 1 and every angle not a multiple of 2π, and I_k < 0 (LEVEL_RECURRENCE.md, Theorem 7), by exact real-root counting for each certified polynomial. Numerically λ_max(H) < λ_max(H_C) in all computed cases, which would give Δ_k < 0 for large k at every level; this is not proved.

Not established: closed forms for k ≥ 21, the sharp starting level of the recurrence and the sign of Δ_k for k > 20, a law for the jumps of the starting level, any explanation of the coefficients, and any physical content of the field theory.
