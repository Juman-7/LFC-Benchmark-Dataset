# Adaptive PID Controller Gain Scheduling for Single Area Multi Source Load Frequency Control: A Comparative Study of Multiple AI Architectures Under Diverse Operating Scenarios Including Renewable Integration
This repository presents an open-access benchmark dataset and simulation framework for adaptive Load Frequency Control (LFC) in a multi-source renewable-integrated power system. The work focuses on real-time PID gain scheduling using machine learning models trained on a PSO-optimized dataset generated under diverse operating conditions.

---

# Overview

Modern power systems with high renewable penetration experience frequent frequency instability due to load variations, reduced inertia, and nonlinear dynamics. Conventional fixed-gain PID controllers fail to maintain consistent performance under varying operating conditions.

To address this limitation, this work develops a supervised learning framework that maps system operating conditions to optimal PID controller gains.

A dataset of approximately 3000 scenarios is generated using MATLAB/Simulink and Particle Swarm Optimization (PSO), considering parameter uncertainties and load disturbances. Multiple AI models are evaluated for adaptive gain prediction under nominal, uncertain, and out-of-distribution conditions.

---

# Key Contributions

- Open-access benchmark dataset for AI-based Load Frequency Control (LFC)
- PSO-based optimal PID gain generation framework
- Multi-source power system (thermal, hydro, gas, wind integration)
- Evaluation under uncertainty and out-of-distribution scenarios
- Comparative study of ANN, Decision Tree, XGBoost, and TabTransformer
- Fully reproducible MATLAB and Python implementation

---

# Repository Structure

```text
LFC-Benchmark-Dataset/
│
├── dataset/              # PSO-generated dataset
├── simulink_model/       # MATLAB/Simulink LFC system
├── ai_models/            # ANN, DT, XGBoost, TabTransformer
├── results/              # Simulation outputs and figures
└── README.md
```

---

# Dataset Description

The dataset is generated under varying operating conditions using PSO.

## Operating Conditions

- Step Load Perturbation (SLP): 1% – 10%
- Parameter uncertainty: ±25%

## Input Features

```text
L1, R, Tsg, Kr, Tr, Tt, Tgh, Trs, Trh,
Tw, bg, cg, Xc, Yc, Tcr, Tf, Tcd,
Kt, Kh, Kg, Kps, Tps, Tg
```

## Output Targets

```text
Kp1, Ki1, Kd1,
Kp2, Ki2, Kd2,
Kp3, Ki3, Kd3
```

---

# AI Models

The following models are implemented and compared:

- Artificial Neural Network (ANN)
- Decision Tree (DT)
- XGBoost
- TabTransformer

---

# Simulation Environment

## MATLAB/Simulink
- MATLAB R2024a
- Simulink

## Python
- Python 3.11
- PyTorch
- Scikit-learn
- XGBoost
- NumPy
- Pandas

---

# System Overview and Methodology

This section presents the proposed Load Frequency Control (LFC) system architecture, dataset generation workflow, and performance evaluation under parameter uncertainty.

---

## 1. LFC System Model

The following figure illustrates the multi-source Load Frequency Control system implemented in MATLAB/Simulink.

![LFC System Model](figures/LFC model.png)

---

## 2. Dataset Generation Workflow

The dataset is generated using a PSO-based optimization framework applied over diverse operating scenarios.

![Workflow 1](figures/workflow 1.png)

---

## 3. AI-Based Gain Scheduling Framework

The machine learning pipeline used for adaptive PID gain prediction is shown below.

![Workflow 2](figures/workflow 2.png)

---

## 4. System Performance Under Uncertainty

The frequency response of the system under parameter variation and disturbance conditions is shown below.

![Frequency Response](figures/Frequency response.png)

---

# Experimental Scenarios

- Nominal operating conditions
- Parametric uncertainty
- Extreme extrapolation cases
- Renewable wind integration
- Monte Carlo simulations

---

# Results Summary

Key findings:

- ANN and Decision Tree show the highest robustness across scenarios
- Decision Tree achieves lowest IAE in multiple cases
- XGBoost shows reduced generalization under unseen conditions
- PSO-based fixed controllers degrade under high uncertainty
- ANN and DT maintain stability under extreme extrapolation cases

---

# Citation

Citation will be updated after publication.

```bibtex
@article{yourpaper2026,
  title={AI-Driven Adaptive PID Gain Scheduling for Multi-Source Load Frequency Control},
  author={To be updated},
  journal={IEEE Access},
  year={2026}
}
```

---

# License

- Dataset: CC BY 4.0 (to be finalized upon release)
- Code: MIT License (recommended)

---

# Contact

To be updated after publication.

---

# Disclaimer

This repository is intended for academic and research purposes only.
