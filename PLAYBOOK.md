# NFL Big Data Bowl 2027
## Combine → NFL Translation Engine

### 1. Project Overview

This project investigates whether 10 Hz NFL Combine tracking data can reveal movement characteristics associated with regular-season NFL performance.

The main goal is to evaluate whether tracking-derived features provide additional information beyond conventional Combine measurements.

### 2. Research Objectives

- Analyze movement patterns from Combine tracking data.
- Engineer features describing speed and directional changes.
- Develop the Cut Efficiency Index (CEI).
- Examine relationships between tracking features and NFL performance.
- Evaluate whether tracking features improve upon conventional athletic measurements.

### 3. Current Dataset Scope

- 510 prospects
- 6,310 Combine tracking attempts
- 215 directional-change events
- Five position groups
- Three draft classes

### 4. Analysis Workflow

1. Data auditing and quality checks.
2. Tracking data regularization at 10 Hz.
3. Attempt-level feature extraction.
4. Player-level feature aggregation.
5. Cut Efficiency Index engineering.
6. Statistical analysis and model evaluation.
7. Interpretation of findings and limitations.

### 5. Statistical Methods

- Spearman rank correlation
- Partial correlation
- Ridge regression
- Permutation testing
- Benjamini–Hochberg multiple-testing correction

### 6. Key Findings

The current exploratory analysis reports:

- Ridge Δ Spearman: WR/TE/DB +0.018, DL −0.031, OL −0.048.
- One of eight statistical tests passed the 10% FDR correction.
- 40-yard reconstruction correlation: 0.912.
- Mean Absolute Error: 0.321 seconds.
- Reconstruction bias: +0.319 seconds.

These results require cautious interpretation and further validation.

### 7. Repository Files

- `bd2027_pipeline.ipynb` — Main analysis notebook.
- `requirements.txt` — Python dependencies.
- `README.md` — Project introduction and summary.
- `docs/methodology.md` — Detailed methodology.
- `docs/results.md` — Reported results.
- `docs/limitations.md` — Limitations and future work.

### 8. Reproducibility

The original notebook is preserved. Competition data is not included in this repository and must be obtained from its official source.

Run the notebook in a compatible Python environment after installing the listed dependencies.

### 9. Limitations and Future Work

- Limited sample size and draft-class coverage.
- Reconstruction bias requiring calibration.
- Results vary across position groups.
- Correlation does not establish causation.
- Independent validation is still needed.

Future work includes improved calibration, additional draft classes, position-specific features, and independent validation.

### 10. Project Status

Research and documentation in progress. Current findings are exploratory, not a validated predictive scouting system.
