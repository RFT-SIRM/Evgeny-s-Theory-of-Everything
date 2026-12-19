# Changelog

## v1.0.0 — 2026-12-17

Initial versioned archival snapshot of the RFT-SIRM research synthesis and evidence archive. The release preserves the dissertation, claim ledger, current evidence snapshot, pinned source revisions, exact external certificates, machine-readable outputs, and reproducibility materials at the release commit. Its scientific scope and remaining limitations are stated in CURRENT_EVIDENCE.md and DISSERTATION.md. The title denotes a research programme, not a completed universal physical theory.

## Unreleased — 2026-12-19

- Updated the field theory records to General-Field-Theory 40fe4fe: the vanishing of the order-3 defect at every level, the level recurrence for every order, the exact closed forms of the normalized limits for orders 4 to 20 (starting levels 3 up to k = 18 and 4 for k = 19, 20) and the negativity of the defects of these orders. Dissertation version 3.4 (Part IV), the claim rows, section 13 of CURRENT_EVIDENCE.md, OP-10 and the source pin.

## Unreleased — 2026-12-18

- Recorded the foundation-stage repository General-Field-Theory: Part IV in the dissertation (version 3.1), two claim rows, section 13 of CURRENT_EVIDENCE.md, OP-10 and the source pin.

## Unreleased — 2026-12-17

- Dissertation version 3.0: the document is now the synthesis of the three parts, with a programme overview, a statement of what connects them and what does not, additional claim rows, two new agenda items and a statement on the use of AI tools.

## 2026-12-17 — research-state updates

- Lean workflow pin moved to Evgeny-Theorem f3f0442, adding the fourth-moment theorem on Sierpiński simplex graphs of every dimension.
- Recorded the Lean proof of the Phi-Genesis quadratic root-shift law and corrected the documents that still listed it as open.
- Recorded the negative radiation-sector result of the radion / Wilson-line study and added OP-9.
- Dissertation version 2.0.

## 2026-11-27

- Updated the Lean workflow pin to Evgeny-Theorem f2d0669, the first revision with the Lean proof of the H12 recurrence for m ≥ 3; recorded that the six operator-definition files behind the exact certificates are unchanged since 4ccfae17.
- Added an exact cross-check of the explicit H12 closed form against the independent CRT certificate (residual polynomial, residual at θ=π for m=3..7, D_m(π) for m=3..8) and wired its unit test into the modular-certificate workflow.
- Updated CURRENT_EVIDENCE, FINAL_STATUS, OPEN_PROBLEMS (OP-8) and README. The explicit polynomial form of H12 remains an external exact certificate, not a Lean-kernel theorem; all other open items are unchanged.

## 2026-11-23

- Recorded a proposed polynomial and Fourier representation for the finite H10 level-five recurrence correction.
- Added an exact-integer checker for equivalence of the two supplied candidate forms and endpoint arithmetic against supplied trace values; it does not derive the candidate from the pinned Lean residual definition.
- Kept the H10 all-level recurrence and affine-form theorems separate from this external candidate-form check.
- Left OP-2 open pending proof that the proposed polynomial equals the pinned Lean residual definition.


This file records material repository changes; the complete chronological record
is the Git commit history.

## 2026-10-16

- Added a sourced theorem dossier for the exact limit and finite-level remainder of the scalar invariant formalized in RFT-Cosmology-Genesis.
- Updated the dissertation, mathematical framework, claims ledger, formalization policy, source map, and provenance notice to record the result and its passing post-merge Lean build without claiming physical validation or cross-model equivalence.

## 2026-10-15

- Added an Apache License 2.0 file for this repository's original contributions.
- Added citation metadata and an attribution boundary for separate upstream projects.
- Clarified that the exact modular/CRT certificate covers finite-level Fourier coefficients and does not prove the all-level higher-moment recurrence.
- Updated the final status and historical addendum to distinguish scientific evidence from repository/CI changes.
- Extended documentation-integrity checks to require license, notice, and citation metadata.
- Preserved prior failed GitHub Actions runs as historical records tied to their original commits.
