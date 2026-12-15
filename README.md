# Emergence of Three-Dimensional Lorentzian Spacetime, Asymptotic Freedom, and Standard Model Lie-Algebraic Structure via Wave Interference of Discrete $p$-adic Energy Levels

## Overview

This repository contains the numerical verification scripts, and presentation materials for the unified number-theoretic quantum gravity framework. We demonstrate how a fundamental zero-dimensional, discrete, non-Archimedean ($p$-adic) microstructure at sub-Planckian scales constructively emerges into macroscopic (3+1)-dimensional Lorentzian spacetime, achieves ultraviolet (UV) finiteness and asymptotic freedom, and generates the Standard Model gauge Lie algebras, fermion mass hierarchy, flavor mixing, and dark matter sector.

### 📚 Publications Registry

| Publication Component | Academic Title | DOI |
| :--- | :--- | :--- |
| **Paper** | Emergence of Three-Dimensional Lorentzian Spacetime, Asymptotic Freedom, and Standard Model Lie-Algebraic Structure via Wave Interference of Discrete $p$-adic Energy Levels | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25141310.svg)](https://doi.org/10.5281/zenodo.25141310) |

---

## Key Theoretical & Observational Highlights

### 1. Emergent $SO(3,1)$ Lorentz Invariance & Singularity Resolution

Ergodic wave interference across the three primary incommensurate prime channels ($p \in \{2, 3, 5\}$) synthesizes a minimal 3D spatial volume element ($\Delta V_{\text{eff}} = \Delta L_{\text{eff}}^3$) and suppresses Lorentz-violating operators by ($\Delta L_{\text{eff}}/L)^2 \lesssim 10^{-32}\text{--}10^{-60}$) in the infrared limit.

Regularizing complex Riemann zeta Euler factors at resonance nodes via a Planck-scale quantum decoherence width ($\Gamma_p$) proves strict boundedness of the Kretschmann curvature scalar ($K \equiv R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma} \le K_{\max} < \infty$), resolving Big Bang and black hole singularities into a geodesically complete de Sitter core.

### 2. UV Finiteness & Asymptotic Freedom

A discrete renormalization-group (RG) flow across ultrametric shells yields one-loop asymptotic freedom in the non-Abelian ($p=3$) color sector ($b_p = \frac{11p - 2N_f}{12\pi \ln p} > 0 for N_f \le 16$), while the strong ultrametric triangle inequality eliminates multi-loop UV divergences without ad-hoc counterterms.

### 3. Cosmological Dynamics & Falsifiable CMB Signatures

**Inflation & Dark Energy:** Primordial phase-locking ($\sigma \to 1^+$) drives de Sitter inflation, while late-time aperiodic prime interference ($\sigma > 1$) coupled with non-local holographic dilution across the cosmological future event horizon ($N_H^{-1} \sim 10^{-123}\text{--}10^{-124}$) reproduces the observed dark energy density ($w_{\text{vac}} \to -1$) without fine-tuning.

**CMB Predictions:** Predicts log-periodic prime harmonics locked at irrational ratios ($\ln 2 : \ln 3 : \ln 5 : \ln 7$) in ($C_{\ell }^{TT}$) residuals and resonant bispectrum non-Gaussianity 
$`(f_{\mathrm{NL}}^{\mathrm{res}} \sim \mathcal{O}(1\text{--}10))`$ within the Planck-allowed window $1.8 \le \sigma \le 2.5$ and $`2.0 \le \gamma \le 35.0`$, directly testable by LiteBIRD and CMB-S4.

### 4. Standard Model Lie Algebras, GUE Quantum Chaos & Flavor Physics

Analytical continuation to the Riemann critical line ($\sigma = 1/2$) links CPT unitarity to critical-line spectral symmetry, while Heisenberg uncertainty fluctuations ($\sigma = 1/2 + \delta\sigma$) generate chiral condensation ($\langle\bar{\psi}\psi\rangle \propto \delta\sigma$), continuous $𝔰𝔲(2)_L \oplus 𝔰𝔲(3)_C$ Lie algebras from Bruhat–Tits tree boundaries, and an exponential fermion mass ladder $`(m_{p,k} \propto p^{k/2}/(k\ln p))`$.

**Why 3 Generations?** Normalized spacings between the lowest three Riemann zeros ($s_1 \approx 1.27$, $s_2 \approx 0.73$) straddle the peak of the Gaussian Unitary Ensemble (GUE) level-repulsion distribution, preventing $s \to 0$ degeneracy and separating fermions into three distinct chiral families ($k \le 34$).

**Neutrino Sector & Leptogenesis:** Löwdin symmetric orthogonalization combined with electroweak Higgs rotation yields an exact unitary PMNS matrix ($\max \vert{}U^\dagger U - \mathbb{I}\vert{} < 3 \times 10^{-15}$) matching PDG 2024 best-fit angles and Dirac CP violation ($\delta_{\text{CP}} \simeq 197^\circ$, $J_{\text{CP}} = -0.0097$ driving primordial leptogenesis). Exponential phase-trapping predicts a Normal Ordering neutrino mass sum of $\sum m_\nu \simeq 0.0589\text{ eV}$ ($R_\nu \simeq 33.89$), testable by CMB-S4 and Euclid.

**Dark Matter Condensation:** Collective Chebyshev bias reversal at the unique coherence window $p_0^* \approx 4.12 \times 10^{10}$ ($k^* \approx 35.3$, $E^* \approx 6.01 \times 10^{13}\text{ GeV}$) transitions discrete particle states into electromagnetically decoupled dark matter condensates and primordial scalar density seeds ($\sqrt{A_s} \approx 4.58 \times 10^{-5}$).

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
  title   = {Emergence of Three-Dimensional Lorentzian Spacetime, Asymptotic Freedom, and Standard Model Lie-Algebraic Structure via Wave Interference of Discrete $p$-adic Energy Levels},
  author  = {Oh, D. H.},
  journal = {preprint zenodo.25141309},
  year    = {2026},
  doi     = {10.5281/zenodo.25141309},
  primaryClass  = {hep-th}
}
```

---

## ⚖️ Intellectual Property & Licensing

* **License:** Openly distributed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** legal framework.
* **Requirement:** Any academic derivative or industrial application must feature clear attribution linking back to the relevant Zenodo DOI registry.
* **Priority Anchor:** Intellectual priority is locked to the Dec 2026 publication logs on Zenodo.

Copyright (c) 2026 Dong Hoon Oh. All Rights Reserved.
