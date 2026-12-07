# RGBPINNFOAM

**AI-Accelerated Computational Fluid Dynamics Framework Integrating OpenFOAM and Physics-Informed Neural Networks**

## Overview

RGBPINNFOAM is an ongoing scientific computing research project focused on integrating OpenFOAM with Physics-Informed Neural Networks (PINNs) to accelerate conventional computational fluid dynamics (CFD) simulations.

The project aims to combine the physical consistency of conventional numerical methods with the computational advantages of scientific machine learning.

## Research Objectives

- Development of a hybrid CFD–PINN computational framework
- Reduction of computational costs in conventional CFD simulations
- Physics-informed modeling of heat transfer and reactive systems
- Development of efficient and scalable scientific computing methods

## Preliminary Benchmark

During the initial development stage, a benchmark problem involving heat transfer and an endothermic reaction in a single spherical catalyst was investigated.

The computational performance of the hybrid framework was compared with that of conventional OpenFOAM simulations.

```mermaid
xychart-beta
    title "Computational Time Comparison"
    x-axis ["OpenFOAM", "RGBPINNFOAM"]
    y-axis "Computational Time (h)" 0 --> 6
    bar [5.71, 3.24]
```

| Performance Metric | Result |
|---|---:|
| Conventional OpenFOAM | 5.71 h |
| RGBPINNFOAM | 3.24 h |
| Computational Time Reduction | **43.2%** |
| Computational Speedup | **1.76×** |
| Computational Time Saved | 2.47 h |

These preliminary results demonstrate the potential of the hybrid CFD–PINN approach to accelerate reactive heat transfer simulations.

Further research is underway to evaluate numerical accuracy, computational efficiency, and scalability for more complex engineering problems.

## Development Environment

- OpenFOAM
- Python
- C++
- PyTorch
- MPI
- NVIDIA CUDA

## Potential Applications

- Computational Fluid Dynamics
- Conjugate Heat Transfer
- Chemical Reaction Engineering
- Chemical Reactor Modeling
- Energy and Hydrogen Technologies
- Scientific Machine Learning

## Development Roadmap

- [x] Initial CFD–PINN framework development
- [x] Single-sphere benchmark simulation
- [x] Preliminary computational performance evaluation
- [ ] Extended numerical validation
- [ ] Application to complex engineering systems
- [ ] Computational performance optimization
- [ ] Development of reusable software modules
- [ ] Public release of approved source code and documentation

## Project Status

**Active Research and Development**

RGBPINNFOAM is being developed as part of graduate research in Chemical Engineering at Hanbat National University, South Korea.

Detailed methodologies, implementation strategies, and additional numerical results are currently being investigated and prepared for academic publication.

Source code and technical documentation will be considered for public release following appropriate research and institutional approval.

## License

To be determined upon the public release of the source code.

## Author

**Byeonggyu Jeon**

Graduate Researcher in Chemical Engineering

Hanbat National University, South Korea
