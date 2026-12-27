# Emergence of $(3+1)$-Dimensional Lorentzian Spacetime, Asymptotic Freedom, and Standard Model Lie-Algebraic Structure via Wave Interference of Discrete $p$-adic Energy Levels

### 📚 Publications Registry

| Publication Component | Academic Title | DOI |
| :--- | :--- | :--- |
| **Paper** | Emergence of $(3+1)$-Dimensional Lorentzian Spacetime, Asymptotic Freedom, and Standard Model Lie-Algebraic Structure via Wave Interference of Discrete $p$-adic Energy Levels | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25689770.svg)](https://doi.org/10.5281/zenodo.25689770) |

---

## Key Theoretical & Observational Highlights

Companion repository for Emergence of (3+1)-Dimensional Lorentzian Spacetime, Asymptotic Freedom, and Standard Model Lie-Algebraic Structure via Wave Interference of Discrete p-adic Energy Levels.

### Overview

This project explores a number-theoretic quantum gravity framework in which discrete, zero-dimensional, non-Archimedean (p-adic) states below the Planck scale assemble into macroscopic (3+1)-dimensional Lorentzian spacetime via multi-prime wave interference.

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
