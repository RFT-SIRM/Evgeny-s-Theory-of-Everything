# Source repositories and provenance

## 1. SU(2)-connected graph operators

URL: [RFT-SIRM/Evgeny-Theorem](https://github.com/RFT-SIRM/Evgeny-Theorem)  
Pinned revision (exact certificates): [4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/4ccfae17ae8d1ed8c9f1c1488ecec87fe9c97d9f)  
Lean build pin (since 27 November 2026): [f2d0669066e45e0bf8525bd0b4caf27177986805](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/f2d0669066e45e0bf8525bd0b4caf27177986805) — contains the H12 Lean recurrence for m ≥ 3; the six operator-definition files are identical at both revisions.
Lean build pin (since 17 December 2026): [Evgeny-Theorem @ f3f0442](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/f3f0442c2070d938d72a7487260d1a50784ab687) — adds the theorem on Sierpiński simplex graphs.

Current evidence boundary:
- H4 all-angle closed formula is Lean-checked for every m ≥ 1.
- H6 and H8 recurrences/affine forms are Lean-checked from m ≥ 3; finite 2→3 bridges are exact polynomial certificates outside Lean's kernel.
- H10 radius-four transport through degree nine and the unconditional recurrence/form are Lean-checked for m ≥ 4/m ≥ 5. The Lean declaration retains the level-five residual as a trace expression; this synthesis archive separately records an exact source-reconstructed external CRT coefficient certificate, not a Lean-kernel coefficient theorem.
- Successful Lean build on the source pin [f3f0442](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/f3f0442c2070d938d72a7487260d1a50784ab687): [Lean formalization run 49933490896](https://github.com/RFT-SIRM/Evgeny-Theorem/actions/runs/49933490896) and [Tests run 49933490501](https://github.com/RFT-SIRM/Evgeny-Theorem/actions/runs/49933490501).
- H6 finite-bridge formalization is discussed in [PR #11](https://github.com/RFT-SIRM/Evgeny-Theorem/pull/11); do not conflate an exact external certificate with a Lean proof.

## 2. Signed-Z2-flux spectral decimation

URL: [RFT-SIRM/Phi-Genesis](https://github.com/RFT-SIRM/Phi-Genesis)  
Pinned revision for the least-eigenvalue identification, convergence and quadratic root-shift results: [Phi-Genesis @ 4f4226e](https://github.com/RFT-SIRM/Phi-Genesis/commit/4f4226e9eb967bf6e95381c049f10ce1f65d0a7d)

Current evidence boundary:
- Schur corner-response and matrix-to-Schur bridge are recorded in merged PRs #21–#26.
- Strict pivot positivity in the bootstrap window was merged in PR #27.
- Shifted quadratic-form interval/nonnegativity results for levels at least 6 were merged in PR #28.
- A1-root uniqueness and convergence of selected roots as Rayleigh minima of the shifted quadratic form were merged in PR #29.
- The pinned revision contains the least-eigenvalue identification, convergence and quadratic root-shift limit. Cases below level 6 remain outside these statements.
- Gate A's full exceptional-set criterion remains open; the mass-index fit is not an established predictive law.

## 3. Exact scalar-invariant limit

URL: [RFT-SIRM/RFT-Cosmology-Genesis](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis)  
Source commit: [2a7782a8a56181313808019202089f167cf09cc2](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/commit/2a7782a8a56181313808019202089f167cf09cc2)

Formal result: PR #3 merged on 16 October 2026. Lean theorem rftInvariant_tendsto, exact remainder rftInvariant_remainder, and exact decomposition rftInvariant_exact_decomposition; post-merge Lean CI [run 38904548580](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/actions/runs/38904548580).

Boundary: this result proves the limit and exact finite-level remainder for the defined scalar formula only. It does not establish an observational fit, physical cosmological interaction, or bridge to either operator family above.

Radion / Wilson-line numerical study: [RFT-Cosmology-Genesis @ f70cd8a](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/commit/f70cd8a1104262fac74bba8ccb20fd9e5595e6b5), [closing report](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/blob/f70cd8a1104262fac74bba8ccb20fd9e5595e6b5/research/ISSUE11_CLOSING_REPORT_2026-12-17.md). Negative result for a radiation sector; open work in [Issue #27](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/issues/27).

Dissertations of the four research parts: [Evgeny-Theorem @ 7763e61](https://github.com/RFT-SIRM/Evgeny-Theorem/commit/7763e6101351876400d062036f69cc4bc56f0a07), [Phi-Genesis @ 631e5e3](https://github.com/RFT-SIRM/Phi-Genesis/commit/631e5e31bda90428e185613010bf56de61845486), [RFT-Cosmology-Genesis @ 2c56fd1](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis/commit/2c56fd1dc17b2f9da62e8eb46bc3683eecd09f09). [General-Field-Theory @ 8e683fd](https://github.com/RFT-SIRM/General-Field-Theory/commit/8e683fd4ab9c6dd38b7e4307df8e30e9e11046f8). These are the current dissertation revisions; the Lean build pins for the first three projects are recorded separately above, and the Part IV results are not Lean-checked.

## 4. Written field-theory results

URL: [RFT-SIRM/General-Field-Theory](https://github.com/RFT-SIRM/General-Field-Theory)  
Mathematical source snapshot: [40fe4fe048e0a4a552f8d412499c9464f58def3b](https://github.com/RFT-SIRM/General-Field-Theory/commit/40fe4fe048e0a4a552f8d412499c9464f58def3b)  
Current status-documentation revision: [8e683fd4ab9c6dd38b7e4307df8e30e9e11046f8](https://github.com/RFT-SIRM/General-Field-Theory/commit/8e683fd4ab9c6dd38b7e4307df8e30e9e11046f8)

Boundary: Part IV consists of written proofs and exact external finite certificates, not Lean-kernel proofs. The mathematical source snapshot covers the low-order defect identities, the all-order level recurrence, and exact data/certificates for closed forms and negativity at orders 4 to 20. The later documentation commit changes citation metadata, README and roadmap only; the underlying mathematical proof and certificate files are unchanged.

## Provenance requirements

For every imported result, record the source path and URL, exact source commit, theorem names and assumptions, whether it was copied or rechecked, successful CI evidence, and any difference between source and synthesis statements. Do not claim independent reproduction merely because a theorem or file appears in a source repository.