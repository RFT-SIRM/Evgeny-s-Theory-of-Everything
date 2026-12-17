# Mathematical framework: current definitions and boundaries

## 1. Trace-moment defects

For a finite-dimensional operator H, the k-th trace moment is Tr(H^k). Given two explicitly defined operators H_C and H_C', define
\[
\Delta_m(H^k,\theta)=\mathrm{Tr}(H_C^k)-\mathrm{Tr}(H_{C'}^k).
\]
The model, graph level, parameter, boundary conditions, and sign convention must be specified. This generic notation does not assert that distinct source projects use the same operator.

## 2. SU(2)-connected Sierpiński-gasket model

For the precise operators in [RFT-SIRM/Evgeny-Theorem](https://github.com/RFT-SIRM/Evgeny-Theorem), the source proves
\[
\Delta_m(H^4,\theta)=-16(3^{m-1}+1)\sin^2\left(\frac{\theta}{2}\right),\qquad m\ge1.
\]
The Lean source declaration and formal hypotheses are authoritative.

The higher-moment status must be recorded by its actual theorem range:

- H6: Lean recurrence and affine form for m ≥ 3; exact 2→3 bridge certified externally, not in Lean's kernel.
- H8: Lean recurrence and affine form for m ≥ 3; exact 2→3 bridge certified externally, not in Lean's kernel.
- H10: unconditional Lean recurrence for m ≥ 4 and affine form for m ≥ 5, using proved radius-four transport through degree nine. The level-five correction D6−3D5 is reconstructed from the pinned graph/operator definitions by a three-prime exact modular computation and signed CRT under an explicit coefficient bound. Its polynomial/Fourier expansion is an exact external certificate; the coefficient expansion is not yet a Lean-kernel theorem. See the calculation report in computational/H10_EXACT_RESIDUAL_2026-11-23.md.

The exact declarations and finite-certificate files are listed in [CURRENT_EVIDENCE.md](CURRENT_EVIDENCE.md). The fourth-moment theorem does not imply higher-moment recurrences; each moment requires its own proof.

## 3. Signed-Z2-flux model

The signed-flux model in [Phi-Genesis](https://github.com/RFT-SIRM/Phi-Genesis) uses its own signed Laplacian, gauge conventions, and spectral-decimation boundary data. Its Lean development proves, for its explicitly defined graph matrices at levels N=6+n, that the selected A1 root is the least eigenvalue, proves convergence of the least-eigenvalue sequence to a limit in an exact rational interval of width 2·10^-36, and transfers the result to the gauge-equivalent signed matrix. The limit is also a zero of the limiting A1 characteristic.

These theorems do not identify the internal graph matrices with the external theta=2π local-face operator, and do not establish an explicit closed form. The quadratic root-shift limit of the selected roots is also Lean-proved. An effective finite-index error bound, the complete exceptional-set criterion, and any extension beyond the stated levels remain open. The predictive interpretation of the mass-index fit is not established. This signed-Z2 model remains distinct from the SU(2) trace-moment model.

## 4. Exact limit of a separately defined scalar invariant

A separate source project defines
\[
I_m(\theta)=-16\frac{3^{m-1}+1}{3^{m+1}+3}\sin^2\left(\frac{\theta}{2}\right).
\]
Its exact decomposition is
\[
I_m(\theta)=-\frac{16}{9}\sin^2\left(\frac{\theta}{2}\right)
-\frac{32}{9(3^m+1)}\sin^2\left(\frac{\theta}{2}\right).
\]
Consequently,
\[
I_\infty(\theta)=-\frac{16}{9}\sin^2\left(\frac{\theta}{2}\right),\qquad
I_m-I_\infty=-\frac{32}{9(3^m+1)}\sin^2\left(\frac{\theta}{2}\right).
\]
The limit and exact remainder are machine-checked in [RFT-Cosmology-Genesis](https://github.com/RFT-SIRM/RFT-Cosmology-Genesis). This scalar theorem does not establish a physical cosmological law or an equivalence with either operator model above.

## 5. What a unified theorem must contain

Any future cross-model theorem must state:
1. the exact mathematical objects and admissible parameters;
2. all hypotheses, quantifiers, and exceptional cases;
3. the map between operator families;
4. the invariant or identity being transferred;
5. a proof that handles boundary and orientation effects;
6. the formal or independent computational evidence and its limitations.

Similarity of graph geometry or numerical behaviour is not a proof of operator equivalence.