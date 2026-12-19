# Current research status

**Status as of 27 November 2026:** H4 is Lean-checked; H6/H8 have Lean recurrences from level 3 plus exact external base-transition certificates; H10 has an unconditional Lean recurrence from level 4, affine form from level 5, and an exact source-reconstructed external CRT certificate for its level-five coefficient. The finite coefficient expansion is not a Lean-kernel theorem. H12 has a Lean-checked recurrence and affine closed form for every m ≥ 3 in the pinned Evgeny-Theorem build; its explicit polynomial form is an exact external certificate, cross-checked here against the independent CRT certificate. The signed-Z2 results are a separate operator family.

## Source and verification snapshot

- Synthesis repository snapshot before this documentation branch: [7f95dd9ce95ee040b2796671be2b6255b509818c](https://github.com/RFT-SIRM/Evgeny-s-Theory-of-Everything/commit/7f95dd9ce95ee040b2796671be2b6255b509818c).
- SU(2) source: [RFT-SIRM/Evgeny-Theorem at 4ccfae17](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f).
- Latest successful Lean formalization build for the same Lean source state: [run 42481191661](https://github.com/RFT-SIRM/Evgeny-Theorem/actions/runs/42481191661), on a7b732a…; the 14 commits from that build to 4ccfae… change documentation/HTML only.
- Lean build pin since 27 November 2026: [Evgeny-Theorem at f2d0669](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/f2d0669066e45e0bf8525bd0b4caf27177986805), which contains the H12 Lean recurrence. The exact certificates computed at 4ccfae17 are unaffected: the six operator-definition files are identical at both revisions.
- Lean toolchain: leanprover/lean4:v4.33.1; Mathlib: v4.33.1.
- Signed-flux source: [RFT-SIRM/Phi-Genesis at a80cc8a0](https://github.com/RFT-SIRM/Phi-Genesis/commit/a80cc8a08ce68bb945d0867fbdfcbea74a20c20f).
- Separate scalar-invariant source: [RFT-SIRM/RFT-Cosmology-Genesis at 2a7782a8](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/commit/2a7782a8a56181313808019202089f167cf09cc2).

## Established results

1. **H4:** all-angle closed formula for every level m ≥ 1, Lean-checked in Evgeny-Theorem.
2. **H6:** all-angle Lean recurrence and affine form for every m ≥ 3. The finite 2→3 transition is supplied by an exact Gaussian-integer polynomial certificate, not yet a Lean-kernel theorem.
3. **H8:** all-angle Lean recurrence and affine form for every m ≥ 3. The finite 2→3 transition is supplied by an exact sparse-polynomial certificate, not yet a Lean-kernel theorem.
4. **H10:** radius-four glued-state diagonal transport through degree nine is Lean-proved for all m ≥ 4; the all-angle recurrence is unconditional for m ≥ 4, and the affine formula is unconditional for m ≥ 5. The level-five correction is reconstructed from the pinned finite graph/operator definitions by a three-prime modular computation and signed CRT, with a uniqueness bound. The finite coefficient expansion is an exact external certificate, not a Lean-kernel theorem.
5. **Phi-Genesis:** Lean identifies the selected A1 root with the least eigenvalue of the internally defined `Q_{6+n}`, proves convergence of the least-eigenvalue sequence, and transfers it to the signed matrix by gauge conjugacy. This does not prove equivalence with the external theta=2π local-face operator.
6. **Scalar invariant:** the separately defined scalar invariant has a Lean-checked exact limit and finite-level remainder in RFT-Cosmology-Genesis.
7. **H12:** Lean proves, for every real θ, D_(m+1)=3 D_m + C_12 for m ≥ 3, the finite bridge D_4=3 D_3 + C_12, and the affine closed form for m ≥ 3 (upstream `FinalClosed12.lean`). The explicit forms D_3=32 s² Q_3 and C_12=−64 s² Q_12 are exact external certificates, not Lean-kernel theorems; this archive's independent CRT certificate confirms C_12 as a polynomial and D_m(π) for m=3..8.

## Still open

- Lean-kernel proofs of the finite H6 and H8 2→3 certificates.
- Lean-kernel proofs of the finite H12 identities D_3=32 s² Q_3 and C_12=−64 s² Q_12.
- A Lean-kernel formalization of the finite H10 coefficient expansion, if a maintainable proof is feasible.
- An all-level path-class explanation for higher-moment cancellation.
- Phi-Genesis effective error bound for the quadratic ratio, explicit limiting-constant identification, Gate A exceptional-set characterization, and small-level extension.
- Complete Gate A exceptional-set characterization.
- Any proved bridge between the SU(2) and signed-Z2 operator families.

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

- General-Field-Theory now contains written proofs that every triangle of the gasket graph has exactly one flux edge (so the order-3 defect vanishes at every level) and that the trace defects of every order satisfy a level recurrence, together with exact finite certificates for the sharp starting levels, the constants and the closed forms of the normalized limits for orders 4 to 15, and that the defects of these orders are negative. These are not Lean proofs.
- No bridge between the operator families and no physical field theory is claimed.
