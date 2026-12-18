# Claims and evidence ledger

The canonical, commit-pinned detail is in [CURRENT_EVIDENCE.md](CURRENT_EVIDENCE.md). This ledger is the at-a-glance status; it must not be read more broadly than the stated objects and hypotheses.

| Claim | Current status | Evidence boundary | Remaining work |
|---|---|---|---|
| SU(2) fourth-moment trace-defect formula | **LEAN-CHECKED** for every m ≥ 1 and theta in R | Source declaration traceDefect_closed in Evgeny-Theorem; exact source revision and CI provenance are pinned in CURRENT_EVIDENCE.md. | No remaining gap for this stated theorem. |
| SU(2) H6 recurrence | **LEAN-CHECKED** for every m ≥ 3, with affine form from level 3 | defectO6_num_growth_recurrence and defectO6_num_affine_growth; exact 2→3 bridge is a Gaussian-integer polynomial certificate, not a Lean-kernel theorem. | Formalize the finite bridge in Lean if feasible. |
| SU(2) H8 recurrence | **LEAN-CHECKED** for every m ≥ 3, with affine form from level 3 | defectO8_succ_num_level4_constant_boundary and defectO8_num_affine_closed_form_from_level3; exact 2→3 bridge is a sparse-polynomial certificate, not a Lean-kernel theorem. | Formalize the finite bridge in Lean if feasible. |
| SU(2) H10 recurrence and level-five coefficient | **LEAN-CHECKED recurrence; EXACT EXTERNAL CRT coefficient certificate** | H10TransportAll_proved establishes radius-four diagonal transport through degree 9; the unconditional recurrence and affine form are Lean-checked. A source-mirroring C++ engine reconstructs the finite level-five/six traces modulo three primes and signed CRT recovers the polynomial for D6−3D5. | The finite coefficient expansion is not yet a Lean-kernel theorem; formalize it in Lean if a maintainable proof is feasible. |
| SU(2) H12 recurrence and affine form | **LEAN-CHECKED** for every real theta and every m >= 3 | The pinned Lean source proves the recurrence and affine closed form. The explicit polynomial identifications of the finite starting trace and recurrence constant are exact external arithmetic certificates, not Lean-kernel theorems. | Formalize the explicit finite polynomial identities in Lean if a maintainable proof is feasible. |
| Phi-Genesis signed-flux spectral result | **LEAN-CHECKED** for the internally defined graph matrices and selected A1 roots at levels 6+n | `sgChosenRoot_isLeast`, `sgLeastEigenvalue_converges`, `sgSignedEigenSet_eq`, `sgSignedLeastEigenvalue_converges`, and the quadratic root-shift limit theorem at the pinned source revision. These results do not identify the internal matrices with the external theta=2pi local-face operator. | Effective finite-index error bound for the quadratic ratio, explicit characterization of the limit, complete Gate A exceptional set, and external local-face operator bridge remain open. |
| Phi-Genesis Gate A is completely closed | **OPEN** | Full exceptional-value characterization is not established. | Derive and independently verify a complete criterion. |
| Mass-index fit is a predictive physical law | **NOT ESTABLISHED** | A numerical fit does not derive a predictive selection rule. | Preregister and test a derived selection rule on held-out cases. |
| Exact limit of the separately defined scalar invariant | **LEAN-CHECKED** in RFT-Cosmology-Genesis | rftInvariant_tendsto, exact decomposition and remainder; separate source project and CI. | No physical-cosmology claim follows. |
| A theorem identifies the SU(2) and signed-Z2 operator families | **OPEN / NOT ESTABLISHED** | The models have distinct definitions; no proved map preserving the required quantities is recorded. | State and prove a precise inter-model map, if one exists. |
| SU(2) fourth-moment trace defect on Sierpiński simplex graphs, d ≥ 2 | **LEAN-CHECKED** for every m ≥ 1 and real theta | `trace_defect_sg_xyz_of_axes`; specified orientation and axis choice; agreement of the coordinate model with the Python builder is tested only. | None for the stated theorem. |
| Phi-Genesis quadratic root-shift law | **LEAN-CHECKED** for the selected A1 roots, levels 6+n | `schurBootstrapA1AtLevel_rootSequence_quadratic_shift_tendsto`. | Effective finite-index error bound. |
| Radiation-like phase from the radion / Wilson-line zero modes | **NOT ESTABLISHED** (negative numerical result) | Finite grid, homogeneous classical system, finite integration range. | Derive a radiation sector from the action. |
| Trace defects of orders 1 and 2 vanish for any two unitary connections on a simple graph | EXACT (proved in General-Field-Theory) | Order 3 reduces to triangle holonomies; vanishing on the gasket verified for m <= 6 |
| Closed forms of the normalized defect limits for orders 4 to 8, with a term odd in sin(theta/2) from order 7 | NUMERICAL | Reconstructed from fits and checked at independent angles; no proof |

## Status vocabulary

- **LEAN-CHECKED:** the exact proposition compiles in the pinned Lean/Mathlib environment under its stated hypotheses.
- **EXACT EXTERNAL CERTIFICATE:** finite algebraic identity verified by exact code, but not checked by Lean's kernel.
- **NUMERICALLY REPRODUCED:** rerunnable finite computation with parameters and outputs.
- **OPEN:** no sufficient proof/certificate is recorded.
- **NOT ESTABLISHED:** current evidence does not justify the stronger claim.

A successful test or CI run validates only the assertion exercised by that workflow. A finite exact certificate is stronger than floating-point agreement but is not automatically a Lean theorem.