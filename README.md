# RGBPINNFOAM

<h3 align="center">
AI-Accelerated Computational Fluid Dynamics Framework
</h3>

<p align="center">
  Integrating OpenFOAM and Physics-Informed Neural Networks
  for Efficient Scientific Computing
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active%20Research-2ea44f?style=for-the-badge">
  <img src="https://img.shields.io/badge/OpenFOAM-CFD-00599C?style=for-the-badge">
  <img src="https://img.shields.io/badge/PyTorch-PINN-EE4C2C?style=for-the-badge">
  <img src="https://img.shields.io/badge/CUDA-GPU-76B900?style=for-the-badge">
</p>

---

## Overview

**RGBPINNFOAM** is an ongoing scientific computing
research project focused on integrating OpenFOAM with
Physics-Informed Neural Networks (PINNs) to accelerate
conventional computational fluid dynamics (CFD)
simulations.

The project aims to combine the physical consistency
of conventional numerical methods with the computational
advantages of scientific machine learning.

---

## Research Objectives

- Development of a hybrid CFD–PINN computational framework
- Reduction of computational costs in conventional CFD
- Physics-informed modeling of heat transfer and reactive systems
- Development of efficient and scalable scientific computing methods

---

## Preliminary Benchmark

During the initial development stage, a benchmark
problem involving **heat transfer and an endothermic
reaction in a single spherical catalyst** was investigated.

The computational performance of the hybrid framework
was compared with that of conventional OpenFOAM simulations.

### Computational Performance

<p align="center">
  <img src="https://img.shields.io/badge/Time%20Reduction-43.2%25-16a085?style=for-the-badge">
  <img src="https://img.shields.io/badge/Speedup-1.76x-0969da?style=for-the-badge">
  <img src="https://img.shields.io/badge/Time%20Saved-2.47h-64748b?style=for-the-badge">
</p>

```mermaid
%%{init: {"theme": "base", "themeVariables": {"xyChart": {"plotColorPalette": "#16a085", "backgroundColor": "#ffffff", "titleColor": "#1e293b", "xAxisLabelColor": "#334155", "yAxisLabelColor": "#334155"}}}}%%
xychart-beta horizontal
    title "Computational Time Comparison"
    x-axis ["OpenFOAM", "RGBPINNFOAM"]
    y-axis "Computational Time (hours)" 0 --> 6
    bar [5.71, 3.24]
```

<p align="center">
  <sub>Lower computational time indicates better performance.</sub>
</p>

### Performance Summary

<div align="center">

| Performance Metric | Conventional OpenFOAM | RGBPINNFOAM |
|:-------------------|:---------------------:|:-----------:|
| Computational Time | 5.71 h | **3.24 h** |
| Relative Speed | 1.00× | **1.76×** |
| Time Reduction | — | **43.2%** |
| Time Saved | — | **2.47 h** |

</div>

> **Key Finding**
>
> The preliminary benchmark demonstrated a **43.2% reduction
> in computational time** compared with conventional
> OpenFOAM, indicating the potential of hybrid CFD–PINN
> methods for accelerating reactive heat transfer simulations.

Further research is underway to evaluate numerical accuracy,
computational efficiency, and scalability for more complex
engineering systems.

---

## Development Environment

<p align="center">
  <img src="https://img.shields.io/badge/OpenFOAM-00599C?style=for-the-badge">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/NVIDIA%20CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white">
  <img src="https://img.shields.io/badge/MPI-555555?style=for-the-badge">
</p>

| Technology | Application |
|:-----------|:------------|
| OpenFOAM | Computational Fluid Dynamics |
| Python | Scientific Computing |
| C++ | Numerical Solver Development |
| PyTorch | Physics-Informed Neural Networks |
| CUDA | GPU-Accelerated Computing |
| MPI | Parallel Computing |

---

## Potential Applications

- Computational Fluid Dynamics
- Conjugate Heat Transfer
- Chemical Reaction Engineering
- Chemical Reactor Modeling
- Energy and Hydrogen Technologies
- Scientific Machine Learning

---

## Development Roadmap

### Phase 1 — Fundamental Framework

- [x] Initial CFD–PINN framework development
- [x] Single-sphere benchmark simulation
- [x] Preliminary computational performance evaluation

### Phase 2 — Framework Extension

- [ ] Extended numerical validation
- [ ] Application to complex engineering geometries
- [ ] Computational performance optimization
- [ ] Scalability evaluation

### Phase 3 — Software Development and Release

- [ ] Development of reusable software modules
- [ ] Preparation of reproducible benchmark cases
- [ ] Technical documentation
- [ ] Public release of approved source code

---

## Project Status

> **Active Research and Development**

RGBPINNFOAM is being developed as part of graduate
research in Chemical Engineering at Hanbat National
University, South Korea.

Detailed methodologies, implementation strategies,
and additional numerical results are currently being
investigated and prepared for academic publication.

Source code and technical documentation will be
considered for public release following appropriate
research and institutional approval.

---

## License

To be determined upon the public release of the
source code.

---

## Author

**Byeonggyu Jeon**

Graduate Researcher in Chemical Engineering

Hanbat National University, South Korea

**Research Interests**

Computational Fluid Dynamics · Physics-Informed Neural
Networks · Scientific Machine Learning · Hydrogen Technologies

---

<p align="center">
  <b>RGBPINNFOAM</b><br>
  Bridging Conventional CFD and Scientific Machine Learning
</p>
