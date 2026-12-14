# Verify-and-Select PID Gain Scheduling for Robust Load Frequency Control

This repository provides an open-access benchmark dataset and MATLAB/Simulink framework for stability-checked PID gain scheduling in a single-area multi-source Load Frequency Control (LFC) system.

The proposed **verify-and-select framework** combines an offline Particle Swarm Optimization (PSO)-generated gain library, Artificial Neural Network (ANN) predictions, nearest-neighbour retrieval, and a robust fixed gain. Candidate controllers are screened using closed-loop pole verification, and the stable candidate with the lowest predicted ITAE is selected.

## Key Contributions

- PSO-optimized gain library containing 3000 scenarios.
- ANN-based gain prediction and 30-nearest-neighbour retrieval.
- Closed-loop stability-margin verification and gain repair.
- ITAE-based candidate selection without online optimization.
- Robustness evaluation under parameter uncertainty and OOD conditions.
- MATLAB/Simulink benchmark models and supporting research resources.

## Dataset Description

The dataset contains 23 input features (load disturbance and 22 plant parameters) and nine optimized PID gains.

| Operating regime | Parameter variation | Load step |
|---|---:|---:|
| Normal | ±25% | 1–10% |
| Hard (OOD) | ±45% | 10–15% |

**PID output variables:**
`Kp1, Ki1, Kd1, Kp2, Ki2, Kd2, Kp3, Ki3, Kd3`

## Main Experimental Findings

| Evaluation | Result |
|---|---|
| Nominal PSO failure rate (500 hard plants) | 16.4% |
| Raw ANN failure rate | 7.2% |
| Proposed framework failure rate | 0/500 |
| Simulink stability validation | 30/30 plants |
| Parameter-estimation errors (standard selector) | 0/200 failures up to ±20% |
| Median ITAE (proposed vs. PSO) | 0.729 vs. 0.797 |
| Online selection time | 1.1 s vs. 239 s for PSO |

The proposed framework achieved approximately **217× faster selection** than same-budget per-scenario Simulink PSO. Ablation analysis showed that stability verification and candidate selection, rather than ANN prediction alone, provide the primary robustness.

## System Model and Results

![LFC System Model](LFC/Figures/LFC_model.png)

![Frequency Response](LFC/Figures/Frequency_response.png)

## Software Requirements

- MATLAB R2024a
- Simulink
- Python 3.11
- PyTorch
- Scikit-learn
- NumPy and Pandas

## Repository Contents

The repository provides the PSO-generated dataset, MATLAB/Simulink LFC models, ANN implementation, supporting scripts, and experimental results.

## Data Availability

The PSO-optimized gain library, MATLAB/Simulink models, and supporting resources are available at:

**https://github.com/Juman-7/LFC-Benchmark-Dataset**

## Citation

Citation information will be updated following publication of the associated research article.

## License

Dataset and source-code licensing terms will be specified in the repository's release documentation.

## Contact

For questions, technical discussions, or reproducibility issues, please open an issue in this repository.

## Disclaimer

This repository is intended for academic and research purposes. Reported stability and performance results are based on the specified models, uncertainty ranges, and simulation experiments; they do not guarantee real-world power-system performance.
