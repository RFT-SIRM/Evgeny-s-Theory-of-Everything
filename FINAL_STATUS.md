# Current research status

**Status as of 19 December 2026:** The SU(2) H4 gasket and simplex identities are Lean-checked on their stated domains; H6/H8, H10 and H12 recurrence results are Lean-checked on their individual level ranges, with finite transitions and coefficient identifications explicitly marked as external certificates where applicable. Phi-Genesis records Lean-checked least-eigenvalue identification, convergence and quadratic root-shift results for its internal signed-flux matrices. RFT-Cosmology-Genesis records the exact theorem for a separately defined scalar invariant and a bounded negative numerical result for the tested radion / Wilson-line system. Part IV adds written proofs and exact finite certificates through order 20, not Lean-kernel proofs. The operator families remain distinct, and no completed physical theory is claimed.

## Source and verification snapshot

- Synthesis repository review baseline: [4eda245bc33927c277dd2fb42a4023b533fee126](https://github.com/RFT-SIRM/Evgeny-s-Theory-of-Everything/commit/4eda245bc33927c277dd2fb42a4023b533fee126).
- SU(2) exact-certificate definition snapshot: [Evgeny-Theorem @ 4ccfae17](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f); pinned Lean build: [Evgeny-Theorem @ f3f0442](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/f3f0442c2070d938d72a7487260d1a50784ab687). The Lean formalization build passed in [run 49933490896](https://github.com/RFT-SIRM/Evgeny-Theorem/actions/runs/49933490896), and its Tests workflow passed in [run 49933490501](https://github.com/RFT-SIRM/Evgeny-Theorem/actions/runs/49933490501).
- Lean toolchain: `leanprover/lean4:v4.33.1`; Mathlib: `v4.33.1`.
- Signed-flux source for the least-eigenvalue and quadratic root-shift results: [Phi-Genesis @ 4f4226e](https://github.com/RFT-SIRM/Phi-Genesis/commit/4f4226e9eb967bf6e95381c049f10ce1f65d0a7d).
- Exact scalar-invariant source: [RFT-Cosmology-Genesis @ 2a7782a8](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/commit/2a7782a8a56181313808019202089f167cf09cc2); post-merge Lean build [run 38904548580](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/actions/runs/38904548580).
- Radion / Wilson-line finite numerical study: [RFT-Cosmology-Genesis @ f70cd8a](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/commit/f70cd8a1104262fac74bba8ccb20fd9e5595e6b5).
- Part IV mathematical source snapshot: [General-Field-Theory @ 40fe4fe](https://github.com/RFT-SIRM/General-Field-Theory/commit/40fe4fe048e0a4a552f8d412499c9464f58def3b); current status documentation: [@ 8e683fd](https://github.com/RFT-SIRM/General-Field-Theory/commit/8e683fd4ab9c6dd38b7e4307df8e30e9e11046f8). The intervening commit changes citation metadata, README and roadmap only; these results are not Lean-kernel proofs.
- The synthesis workflows all passed on the review baseline: [Lean build, run 50470835249](https://github.com/RFT-SIRM/Evgeny-s-Theory-of-Everything/actions/runs/50470835249), [exact modular certificate, run 50470835302](https://github.com/RFT-SIRM/Evgeny-s-Theory-of-Everything/actions/runs/50470835302), and [documentation/reference audit, run 50470835232](https://github.com/RFT-SIRM/Evgeny-s-Theory-of-Everything/actions/runs/50470835232).

## Established results

1. **H4:** all-angle closed formula for every level m ≥ 1, Lean-checked in Evgeny-Theorem.
2. **H6:** all-angle Lean recurrence and affine form for every m ≥ 3. The finite 2→3 transition is supplied by an exact Gaussian-integer polynomial certificate, not yet a Lean-kernel theorem.
3. **H8:** all-angle Lean recurrence and affine form for every m ≥ 3. The finite 2→3 transition is supplied by an exact sparse-polynomial certificate, not yet a Lean-kernel theorem.
4. **H10:** radius-four glued-state diagonal transport through degree nine is Lean-proved for all m ≥ 4; the all-angle recurrence is unconditional for m ≥ 4, and the affine formula is unconditional for m ≥ 5. The level-five correction is reconstructed from the pinned finite graph/operator definitions by a three-prime modular computation and signed CRT, with a uniqueness bound. The finite coefficient expansion is an exact external certificate, not a Lean-kernel theorem.
5. **Phi-Genesis:** Lean identifies the selected A1 root with the least eigenvalue of the internally defined `Q_{6+n}`, proves convergence of the least-eigenvalue sequence, and transfers it to the signed matrix by gauge conjugacy. This does not prove equivalence with the external theta=2π local-face operator.
6. **Scalar invariant:** the separately defined scalar invariant has a Lean-checked exact limit and finite-level remainder in RFT-Cosmology-Genesis.
7. **H12:** Lean proves, for every real θ, D_(m+1)=3 D_m + C_12 for m ≥ 3, the finite bridge D_4=3 D_3 + C_12, and the affine closed form for m ≥ 3 (upstream `FinalClosed12.lean`). The explicit forms D_3=32 s² Q_3 and C_12=−64 s² Q_12 are exact external certificates, not Lean-kernel theorems; this archive's independent CRT certificate confirms C_12 as a polynomial and D_m(π) for m=3..8.
8. **Part IV — General-Field-Theory:** written proofs show Δ₁ = Δ₂ = 0 for any two unitary connections on a simple graph, Δ₃ reduces to triangle holonomies, and Δ₃ vanishes for the pinned gasket flux placement. A written proof gives the all-order level recurrence. Exact external certificates establish the closed forms and negativity for orders 4 to 20; these are not Lean-kernel results.

## Still open

- Lean-kernel proofs of the finite H6 and H8 2→3 certificates.
- Lean-kernel proofs of the finite H12 identities D_3=32 s² Q_3 and C_12=−64 s² Q_12.
- A Lean-kernel formalization of the finite H10 coefficient expansion, if a maintainable proof is feasible.
- An all-level path-class explanation for higher-moment cancellation.
- Phi-Genesis effective error bound for the quadratic ratio, explicit limiting-constant identification, Gate A exceptional-set characterization, and small-level extension.
- Any proved bridge between the SU(2) and signed-Z2 operator families.
- General-Field-Theory: exact closed forms and negativity for orders 21 and above, a structural explanation of the coefficients and starting-level jumps, and any physical interpretation remain open.

## Merge decision

This repository is maintained as a carefully sourced research synthesis, not as a completed universal theory and not as a claim of equivalence between the distinct operator models. The H10 source-reconstruction files, report, exact artifact, and CI workflow are published together on main.

## Update, 17 December 2026

- The theorem on Sierpiński simplex graphs of every dimension d ≥ 2 is Lean-checked upstream and built by the pinned workflow.
- The Phi-Genesis quadratic root-shift limit is Lean-checked upstream.
- The radion / Wilson-line study is closed with a negative numerical result; a radiation sector remains open ([Issue #27](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/issues/27)).

No bridge between the operator families and no physical theory of everything is claimed.

## Update, 18 December 2026

- A fifth repository, General-Field-Theory, records the foundation of a field theory on the programme's graphs. It contains proved elementary statements about the low-order trace defects and numerical results with closed forms for the normalized limits up to order 8, with explicit statuses and no Lean proofs.
- No bridge between the operator families and no physical field theory is claimed.

## Update, 19 December 2026

- General-Field-Theory now contains written proofs that every triangle of the gasket graph has exactly one flux edge (so the order-3 defect vanishes at every level) and that the trace defects of every order satisfy a level recurrence, together with exact finite certificates for the sharp starting levels, the constants and the closed forms of the normalized limits for orders 4 to 20, and that the defects of these orders are negative. These are not Lean proofs.
- No bridge between the operator families and no physical field theory is claimed.
