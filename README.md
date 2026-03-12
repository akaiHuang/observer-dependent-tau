# Observer-Dependent Arrow of Time

**Author:** Sheng-Kai Huang

**Paper V** in the tau framework series.

## Abstract

We define an observer-dependent temporal asymmetry parameter tau_O = 1 - F(rho, R_O(N_O(rho))) where the observer O selects the accessible subalgebra. We prove four theorems (monotonicity, threshold, subadditivity, complementary uncertainty) establishing that different observers generically see different arrows of time. The complementary uncertainty theorem shows that the total temporal asymmetry across mutually unbiased observers has a strictly positive lower bound: the arrow of time cannot be simultaneously eliminated from all complementary perspectives.

## Key Results

- **Observer-dependent tau**: tau_O depends on observer's accessible algebra
- **Monotonicity theorem**: More information access -> smaller tau (proved via DPI)
- **Complementary uncertainty theorem**: Sum of tau_i >= (d+1) - sqrt(2(d+1)) > 0 (tight bound)
  - For qubits: g(2) = 3 - sqrt(6) ~ 0.551
  - Proof uses: dephasing fidelity, 2-design sum rule, Cauchy-Schwarz

## Physical Interpretation

The complementary uncertainty theorem is the temporal analogue of the Maassen-Uffink entropic uncertainty relation: total irreversibility across complementary observers has a positive floor. An observer who perfectly retrodicts in one basis must be maximally ignorant in a complementary basis.

## Testable Predictions

| # | Prediction | Platform |
|---|------------|----------|
| 1 | Quantum eraser: tau = 0.293 (signal), tau = 0 (idler+signal) | Photonic setup |
| 2 | MUB sum >= 0.551 for qubit | Ion trap / NMR |
| 3 | Monotonic interpolation for amplitude damping | Superconducting qubit |

## Series

- [Paper I: Petz Recovery Unification](https://github.com/akaiHuang/petz-recovery-unification)
- [Paper II: Gravitational Thermal Attenuator](https://github.com/akaiHuang/gravitational-tau-channel)
- [Paper III: Dark Matter from Running G](https://github.com/akaiHuang/dark-matter-running-g)
- [Paper IV: Tau Unification Framework](https://github.com/akaiHuang/tau-unification-framework)
- **Paper V: Observer-Dependent Tau** (this repository)

## Files

- `paper/paper5_observer_dependent_tau.tex` - Main paper (6 pages)
- `paper/paper5_observer_dependent_tau.pdf` - Compiled PDF
- `paper/paper5_supplemental.tex` - Supplemental material

## License

MIT
