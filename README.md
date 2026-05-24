# Adaptive PID Controller Gain Scheduling for Single Area Multi Source Load Frequency Control: A Comparative Study of Multiple AI Architectures Under Diverse Operating Scenarios Including Renewable Integration

This repository contains an open-access benchmark dataset, MATLAB/Simulink models and machine learning implementations for adaptive Load Frequency Control (LFC) in renewable integrated multi source power systems.

The proposed framework investigates real time adaptive PID gain prediction using machine learning models trained on a large scale PSO optimized dataset generated under diverse operating conditions and parametric uncertainties.

---

# Overview

Modern low-inertia power systems with renewable energy integration experience significant frequency instability due to fluctuating generation, load uncertainty, and nonlinear dynamic behavior. Conventional fixed gain PID controllers often fail to maintain satisfactory dynamic performance across varying operating conditions.

To address this challenge, this project develops a supervised learning framework that predicts optimal PID controller gains based on current system operating conditions.

A comprehensive dataset consisting of approximately 3000 operating scenarios was generated using MATLAB/Simulink and Particle Swarm Optimization (PSO). Multiple AI models were trained and evaluated for adaptive PID gain scheduling under nominal, uncertain, and out-of-distribution operating conditions.

---

# Key Contributions

- Open access benchmark dataset for AI based Load Frequency Control (LFC)
- PSO optimized adaptive PID gain scheduling framework
- Multi source power system including thermal, hydro, gas, and renewable wind dynamics
- Evaluation under parametric uncertainty and unseen operating conditions
- Comparative analysis of ANN, Decision Tree, XGBoost, and TabTransformer models
- Reproducible MATLAB and Python implementation

---

# Repository Structure

```text
LFC-Benchmark-Dataset/
│
├── Dataset/                 # PSO-optimized benchmark dataset
├── simulink_model/          # MATLAB/Simulink LFC models
├── AI_Models/               # ANN, DT, XGBoost, TabTransformer
└── README.md
```

---

# Dataset Description

The dataset was generated using Particle Swarm Optimization (PSO) across diverse operating conditions with:

- Step Load Perturbation (SLP): 1% – 10%
- Parametric uncertainty: ±25%

## Input Features

```text
L1, R, Tsg, Kr, Tr, Tt, Tgh, Trs, Trh,
Tw, bg, cg, Xc, Yc, Tcr, Tf, Tcd,
Kt, Kh, Kg, Kps, Tps, Tg,
```

## Output Targets

```text
Kp1, Ki1, Kd1,
Kp2, Ki2, Kd2,
Kp3, Ki3, Kd3
```

The dataset establishes a mapping between system operating conditions and optimal PID controller parameters.

---

# AI Models

The following machine learning models are implemented and evaluated:

- Artificial Neural Network (ANN)
- Decision Tree (DT)
- XGBoost
- TabTransformer

---

# Simulation Environment

## MATLAB Environment

- MATLAB R2024a
- Simulink

## Python Environment

- Python 3.11
- PyTorch
- Scikit-learn
- XGBoost
- NumPy
- Pandas

---

# Benchmark Tasks

This repository supports the following benchmark tasks:

- Adaptive PID gain prediction
- Stability assessment
- Frequency response evaluation
- Robustness analysis under uncertainty
- Out-of-distribution generalization testing

---

# Experimental Scenarios

The framework was evaluated under:

- Nominal operating conditions
- Randomized parameter uncertainty
- Out-of-distribution extrapolation
- Renewable wind integration
- Monte Carlo stability analysis

---

# Results Summary

Experimental results demonstrate that:

- Fixed-gain PSO controllers may fail under severe uncertainty conditions
- ANN and Decision Tree models achieve superior stability robustness
- Decision Tree achieved the lowest IAE and ITAE under multiple operating conditions
- XGBoost showed reduced extrapolation capability under unseen disturbances
- AI-based adaptive gain scheduling significantly improves robustness compared to fixed-gain controllers

---

# Citation

If you use this dataset or repository in your research, please cite:

```bibtex
@article{yourpaper2026,
  title={AI-Driven Adaptive PID Gain Scheduling for Multi-Source Load Frequency Control},
  author={Your Name},
  journal={IEEE Access},
  year={2026}
}
```

---

# License

Dataset License: CC BY 4.0  
Code License: MIT License

---

# Contact

For questions, collaboration, or research inquiries:

- Your Name
- Email: your_email@example.com

---

# Disclaimer

This repository is intended for academic and research purposes only.
