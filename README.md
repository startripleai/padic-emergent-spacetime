# Emergence of $(3+1)$-Dimensional Lorentzian Spacetime, Asymptotic Freedom, and Standard Model Lie-Algebraic Structure via Wave Interference of Discrete $p$-adic Energy Levels

## Overview

This repository contains the numerical verification scripts, and presentation materials for the unified number-theoretic quantum gravity framework. We demonstrate how a fundamental zero-dimensional, discrete, non-Archimedean ($p$-adic) microstructure at sub-Planckian scales constructively emerges into macroscopic (3+1)-dimensional Lorentzian spacetime, achieves ultraviolet (UV) finiteness and asymptotic freedom, and generates the Standard Model gauge Lie algebras, fermion mass hierarchy, flavor mixing, and dark matter sector.

### 📚 Publications Registry

| Publication Component | Academic Title | DOI |
| :--- | :--- | :--- |
| **Paper** | Emergence of $(3+1)$-Dimensional Lorentzian Spacetime, Asymptotic Freedom, and Standard Model Lie-Algebraic Structure via Wave Interference of Discrete $p$-adic Energy Levels} | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25689770.svg)](https://doi.org/10.5281/zenodo.25689770) |

---

## Key Theoretical & Observational Highlights

Companion repository for "Emergence of (3+1)-Dimensional Lorentzian Spacetime, Asymptotic Freedom, and Standard Model Lie-Algebraic Structure via Wave Interference of Discrete p-adic Energy Levels" by D. H. Oh (December 27, 2026 revision; DOI: 10.5281/zenodo.25141310).

Overview

This project explores a number-theoretic quantum gravity framework in which discrete, zero-dimensional, non-Archimedean (p-adic) states below the Planck scale assemble into macroscopic (3+1)-dimensional Lorentzian spacetime via multi-prime wave interference.
• Emergent (3+1)D Lorentzian geometry: Three orthogonal spatial axes arise from ergodic phase trajectories of the incommensurate log-frequencies \(\{\ln 2, \ln 3, \ln 5\}\) on \(\mathbb{T}^{3}\) (\(\Delta V_{\mathrm{eff}} = \Delta L_{\mathrm{eff}}^3\)), paired with emergent causal time from Wigner phase delays \(\delta t_p = t_P \eta_p\) across Riemann zeta Euler factors \((1 - p^{-s})^{-1}\).
• Regularized homogeneous cosmology: A Lorentzian regulator \(\mathcal{R}_p(\sigma, t) = \eta_p / (\eta_p^2 + \Gamma_p^2)\) with either a constant Planckian floor \(\Gamma_p \ge \Gamma_0 > 0\) or \(\Gamma_p \ge \Gamma_0 p^{1-\sigma}(\ln p)^\alpha\) (α > 0) bounds the vacuum energy density and Kretschmann scalar (\(K \le K_{\max} < \infty\)) in spatially flat FLRW cosmology.
• Discrete RG flow: A forward-difference beta function \(\beta(g_p) = +\frac{2}{\ln p}[g_p(k) - g_p(k+1)]\) across ultrametric shells \(S_k = p^k\mathbb{Z}_p \setminus p^{k+1}\mathbb{Z}_p\) gives one-loop asymptotic freedom in the p = 3 sector (\(N_f \le 16\)) using a phenomenological \((2\pi / \ln p)\) normalization factor and compact-coset regulation on fixed shells.
• Cosmological dynamics and CMB targets: Primordial phase-locking (σ → 1⁺) drives de Sitter expansion, while late-time aperiodic interference (σ > 1) combined with future-event-horizon holographic dilution (\(N_H^{-1} \sim 10^{-123}\text{--}10^{-124}\)) suppresses vacuum energy (\(w_{\mathrm{vac}} \to -1\)). The Planck-compatible window is 1.8 ≤ σ ≤ 2.5 and 2.0 ≤ γ ≤ 35.0, with log-periodic prime harmonics (\(\ln 2 : \ln 3 : \ln 5 : \ln 7\)) and resonant non-Gaussianity \(f_{\mathrm{NL}}^{\mathrm{res}} \sim \mathcal{O}(1\text{--}10)\).
• Gauge structure, flavor, and coherence window: Fluctuations δσ = σ - 1/2 > 0 around the critical line generate a chiral condensate \(\langle\bar{\psi}\psi\rangle \propto \delta\sigma\), \(\mathfrak{su}(2)_L \oplus \mathfrak{su}(3)_C \oplus \mathfrak{u}(1)_Y\) generators via an adelic Cartan–Iwasawa place-correspondence ansatz (\(K_p = \mathrm{PGL}(p, \mathbb{Z}_p) \leftrightarrow K_\infty = \mathrm{PSU}(p)\)) and finite Heisenberg–Weyl / Clifford–Weyl embeddings on \(\mathcal{H}_p \simeq \mathbb{C}^p\), depth-quantized fermion masses (k ≤ 34), a unitary PMNS parametrization via Löwdin orthogonalization and electroweak Higgs rotation, Normal Ordering neutrino masses (\(\sum m_\nu \simeq 0.0589\,\mathrm{eV}\)), and a collective coherence window at \(p_0^* \approx 4.12 \times 10^{10}\) (\(k^* \approx 35.26\), \(E^* \approx 6.01 \times 10^{13}\,\mathrm{GeV}\)).


## Key Numerical Benchmarks

| Quantity | Value / Range | Notes |
| :--- | :--- | :--- |
| CMB-allowed window | 1.8 ≤ σ ≤ 2.5, 2.0 ≤ γ ≤ 35.0 | Evaluated at $\mathcal{A}_0 = 0.03\) over \(\ell \in [2, 2000]$ |
| Charged-lepton depth ratios | 1 : 163.8 : 2726 | p = 2, manually assigned $k \in \{1, 25, 34\}$ |
| Pure p = 2 lifetime ratio |	$\tau_\mu / \tau_{\tau,\mathrm{lep}} \simeq 1.28 \times 10^6$	| $\mathrm{dof} = 1$; total ratio $7.16 \times 10^6 uses $\mathcal{B}_{\mathrm{exp}} = 17.8\% (\mathrm{dof} = 0)$ |
| Neutrino mass sum (NO)	| $\sum_{i=1}^3 m_i \simeq 0.0589\,\mathrm{eV}$	| Inputs $\kappa \simeq 0.517$, $m_1 \simeq 0.18\,\mathrm{meV} (m_2 \simeq 8.61\,\mathrm{meV}$, $m_3 \simeq 50.11\,\mathrm{meV})$ |
| Coherence threshold $p_{0}^{*}$ | $4.12 \times 10^10 (k^* \approx 35.26)$	| $\Delta\mathcal{E}_{\mathrm{coh}} \simeq 4.58 \times 10^{-5}$ at $\sigma_{\mathrm{seed}} \simeq 0.7265$; $4.00 \times 10^{-28}$ at $\sigma = 1.80$ |

## Parameter Accounting

Table III of the manuscript separates manually assigned inputs ($N_{\mathrm{input}}$) from observables ($N_{\mathrm{obs}}$): the PMNS fit uses the flavor assignment (3, 2, 5) and four Higgs-sector rotation parameters $(\phi_{12}, \phi_{23}, \phi_{13}, \phi_H) = (-25.93^\circ, -2.52^\circ, -3.83^\circ, 9.53^\circ)$ as a phenomenological unitary parametrization ($\mathrm{dof} \le 0$), and static or axisymmetric black-hole interiors remain outside the homogeneous FLRW curvature bound.

## The key improvements in this revised version include:
1. Asymptotic Convergence and Horizon Cutoff Bounds (Sec. II.B): We established rigorous convergence conditions for the prime-channel vacuum energy sum across all σ > 1 by introducing explicit asymptotic lower bounds on the quantum decoherence width \(\Gamma _{p}\) alongside an infrared cutoff on the future event horizon degrees of freedom \(N_H(t)\).
2. Scope of Cosmological Singularity Resolution (Sec. II.B): We clarified that our proof of bounded Kretschmann curvature (\(K \le K_{\max} < \infty\)) applies strictly to initial homogeneous cosmological (Big Bang) singularities within the spatially flat FLRW metric, while explicitly noting the extension requirements for inhomogeneous black-hole interiors.
3. Discrete Renormalization-Group Flow and Compact-Shell Finiteness (Sec. II.C): We corrected the sign convention in the discrete forward-difference RG beta function, clarified the phenomenological phase-space measure normalization, and demonstrated how the decomposition of fixed ultrametric shells \(S_{k}\) into (p-1) compact cosets regulates intra-shell multi-loop sub-divergences.
4. Mathematical Bridge to Continuous Gauge Algebras (Sec. V.D): We explicitly formulated the derivation of the Standard Model gauge algebra \(\mathfrak{su}(3)_C \oplus \mathfrak{su}(2)_L \oplus \mathfrak{u}(1)_Y\) through an adelic place-correspondence ansatz (\(K_p \leftrightarrow K_\infty\)) and a concrete finite Hilbert-space Clifford--Weyl operator embedding on depth-1 cylinder subspaces.
5. Separation of Inputs, Fitted Observables, and Predictions (Sec. V.C–V.F, Table III): We added a dedicated summary table (Table III) explicitly separating manually assigned discrete/continuous inputs, fitted observables, genuine parameter-free predictions, and effective degrees of freedom (\(\mathrm{dof}\)) across the charged-lepton, PMNS, and neutrino-mass sectors.
6. Full Numerical and Notational Synchronization (Sec. V.G, Table VI): We synchronized all numerical evaluations of the collective prime coherence amplitude \(\Delta\mathcal{E}_{\mathrm{coh}}\) at \(p_0^* \approx 4.12 \times 10^{10}\) across all cosmic epochs and standardized dimensional terminology to (3+1)-dimensional Lorentzian spacetime throughout the manuscript.

## Numerical Verification & Technical Notes

All numerical results in Tables I–V, the unitary PMNS matrix (Eqs. 35–36), and the Normal Ordering neutrino mass sum (0.0589 eV) can be independently reproduced by running:

python code/padic_verify_results09.ipynb[`padic_verify_results09.ipynb`](padic_verify_results09.ipynb)

python code/Equation-to-Figure_Generation12.ipynb[`Equation-to-Figure_Generation12.ipynb`](Equation-to-Figure_Generation12.ipynb)

For a detailed analytical breakdown of the octave geometric factor $`G(\sigma) = \frac{1 - 2^{1-2\sigma}}{2\sigma - 1}`$ and late-universe vacuum screening at $\sigma = 2.00$ in Table V, see the Table V Technical Note.[`technical_note.md`](technical_note.md)

## 🛠️ Installation & Usage

### Prerequisites
The core execution pipeline requires a standardized mathematical computing environment:
* **Python 3.10+**
* **NumPy** (Tensor matrix array operations)
* **Matplotlib** (Geometric rendering and plot mapping)

### Quick Start Pipeline
Execute the following commands in your host terminal architecture to clone the repository and initialize the visualization kernels:

```bash
# 1. Clone the master simulation tree
git clone https://github.com
cd padic-emergent-spacetime

# 2. Launch the target notebook environments inside VS Code or Jupyter
jupyter notebook padic_verify_results09.ipynb
```

Run all active cells sequentially within each notebook to reproduce the verified physical bounds and output graphic files directly into your local workspace directory.

## Citation

If you find this work useful in your research, please cite:

```bibtex
@article{Oh2026padic,
  title   = {Emergence of $(3+1)$-Dimensional Lorentzian Spacetime, Asymptotic Freedom, and Standard Model Lie-Algebraic Structure via Wave Interference of Discrete $p$-adic Energy Levels},
  author  = {Oh, D. H.},
  journal = {10.5281/zenodo.25689770},
  year    = {2026},
  doi     = {10.5281/zenodo.25689770},
  primaryClass  = {hep-th}
}
```

---

## ⚖️ Intellectual Property & Licensing

* **License:** Openly distributed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** legal framework.
* **Requirement:** Any academic derivative or industrial application must feature clear attribution linking back to the relevant Zenodo DOI registry.
* **Priority Anchor:** Intellectual priority is locked to the Dec 2026 publication logs on Zenodo.

Copyright (c) 2026 Dong Hoon Oh. All Rights Reserved.
