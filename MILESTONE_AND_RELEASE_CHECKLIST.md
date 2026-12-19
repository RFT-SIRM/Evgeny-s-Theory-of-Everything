# Research milestone and release checklist

## Current milestone: reproducible synthesis with explicit evidence boundaries

**Status as of 19 December 2026.** This repository is a versioned research synthesis and reproducibility archive. It records results from several distinct source projects; it does not claim that their operators are equivalent or that a completed universal physical theory has been established.

## Established and verified

- [x] SU(2)-connected Sierpiński-gasket H4 trace-defect identity for every level m >= 1, Lean-checked upstream.
- [x] Sierpiński-simplex H4 trace-defect identity for every dimension d >= 2 and every level m >= 1, Lean-checked upstream under its stated orientation and axis hypotheses.
- [x] H6 and H8 all-angle recurrences and affine forms for every m >= 3, Lean-checked; their finite 2-to-3 transitions have exact external certificates, not Lean-kernel proofs.
- [x] H10 unconditional all-angle recurrence for every m >= 4 and affine form for every m >= 5, Lean-checked.
- [x] H10 level-five recurrence coefficient reconstructed from the pinned graph/operator definitions by exact three-prime modular computation and signed CRT; the coefficient expansion is an external certificate, not a Lean-kernel theorem.
- [x] H12 all-angle recurrence and affine form for every m >= 3, Lean-checked.
- [x] Explicit H12 finite polynomial identifications cross-checked against the independent CRT certificate; these identifications remain exact external certificates, not Lean-kernel theorems.
- [x] Phi-Genesis least-eigenvalue identification, convergence, and quadratic root-shift limit for the specified internal signed-flux graph matrices, Lean-checked.
- [x] Exact limit and finite-level remainder theorem for the separately defined scalar invariant, Lean-checked in RFT-Cosmology-Genesis.
- [x] Negative numerical result recorded for the tested homogeneous radion / Wilson-line system: no radiation-like phase was obtained in the finite tested run. This is not a theorem about all initial data or a global physical no-go result.
- [x] Part IV (General-Field-Theory): written proofs of the low-order trace-defect identities and the all-order level recurrence; exact external finite certificates for sharp starting levels, normalized closed forms and negativity for orders 4 to 20. These are not Lean-kernel proofs.
- [x] Numerical holdouts, sparse-trace checks, exact finite certificates, machine-readable outputs, and reproduction instructions retained with explicit evidence boundaries.

## Remaining mathematical work

- [ ] Formalize the finite H6 2-to-3 transition in Lean, if a maintainable proof is feasible.
- [ ] Formalize the finite H8 2-to-3 transition in Lean, if a maintainable proof is feasible.
- [ ] Formalize the explicit H10 finite coefficient expansion in Lean, if a maintainable proof is feasible.
- [ ] Formalize the explicit H12 finite polynomial identifications in Lean, if a maintainable proof is feasible.
- [ ] Extend the H6 path-class cancellation explanation beyond the finite first-level calculation.
- [ ] Give an effective finite-index error bound and a sharper characterization of the limit in Phi-Genesis.
- [ ] Complete the Phi-Genesis Gate A exceptional-set criterion.
- [ ] Prove a precise bridge between the SU(2)-connected and signed-Z2-flux operator families, if such a bridge exists.
- [ ] Derive a radiation sector from the relevant action, if the physical model supports one.
- [ ] Establish any predictive mass-index mechanism from a derived rule and prospective held-out tests.
- [ ] Extend the General-Field-Theory closed-form and negativity certificates beyond order 20; explain the coefficient structure and starting-level jumps.

## Pinned source revisions

- **Evgeny-Theorem:** Lean build pin `f3f0442c2070d938d72a7487260d1a50784ab687`. The exact finite certificates use the graph/operator definitions pinned at `4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f`; the six operator-definition files are unchanged at the later Lean build pin.
- **Phi-Genesis:** `4f4226e9eb967bf6e95381c049f10ce1f65d0a7d` for the least-eigenvalue and quadratic root-shift results.
- **RFT-Cosmology-Genesis:** `2a7782a8a56181313808019202089f167cf09cc2` for the exact scalar-invariant theorem and `f70cd8a1104262fac74bba8ccb20fd9e5595e6b5` for the radion / Wilson-line numerical study.
- **General-Field-Theory:** mathematical source snapshot `40fe4fe048e0a4a552f8d412499c9464f58def3b`; current status documentation `8e683fd4ab9c6dd38b7e4307df8e30e9e11046f8`. The intervening upstream commit changes citation metadata and status documentation only; Part IV is not Lean-checked.

The canonical theorem statements, source links, build provenance, and evidence boundaries are maintained in [CURRENT_EVIDENCE.md](CURRENT_EVIDENCE.md) and [references/SOURCE_REPOSITORIES.md](references/SOURCE_REPOSITORIES.md).

## Release gate

The initial versioned archive `v1.0.0` was published on 17 December 2026. That tag remains the immutable archival snapshot; changes merged to `main` after the tag are not part of the `v1.0.0` release.

For any subsequent release, use a release-candidate commit for which the documentation/reference audit, exact modular-certificate workflow, and pinned Lean build have all completed successfully. The release description must identify this as a research synthesis and evidence archive, not as a completed universal Theory of Everything, and must preserve the distinction between Lean-kernel proofs, exact external certificates, and finite numerical evidence. When preparing the next version, update the version and release date in `CITATION.cff` together with the matching Git tag. For Zenodo, retain `CITATION.cff` as the single source of citation metadata; do not add a competing `.zenodo.json` unless Zenodo-specific metadata later makes it necessary.

## License and provenance boundary

The repository's original synthesis documentation, scripts, and configuration are licensed under Apache-2.0. Upstream repositories remain separate works under their own licenses and notices; this repository does not relicense their source files. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

