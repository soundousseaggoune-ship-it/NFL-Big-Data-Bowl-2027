# NFL Big Data Bowl 2027
## Combine → NFL Translation Engine

This project investigates whether 10 Hz NFL Combine tracking data reveals movement characteristics associated with regular-season NFL performance, and whether those features add information beyond conventional Combine measurements.

### Research Questions

- Can tracking data reveal movement traits not captured by standard testing metrics?
- Does the Cut Efficiency Index (CEI) relate to NFL performance?
- Do tracking-derived features add information beyond conventional Combine metrics?
- Do these relationships differ across position groups?

### Current Analysis Scope

- 510 prospects
- 6,310 Combine tracking attempts
- 215 detected directional-change events
- Five position groups across three draft classes

### Methodology

The pipeline includes data auditing, 10 Hz regularization, attempt-level feature extraction, player-level aggregation, CEI engineering, Spearman and partial correlation, Ridge regression, permutation testing, and Benjamini–Hochberg correction.

See [Methodology](docs/methodology.md).

### Selected Results

- Ridge-model changes in Spearman correlation: WR/TE/DB +0.018, DL −0.031, OL −0.048.
- One of eight statistical tests passed Benjamini–Hochberg correction at a 10% false discovery rate.
- 40-yard reconstruction: correlation 0.912, MAE 0.321 seconds, bias +0.319 seconds.

These findings are exploratory and require cautious interpretation. See [Results](docs/results.md) and [Limitations](docs/limitations.md).

### Repository Structure

```text
NFL-Big-Data-Bowl-2027/
├── README.md
├── PLAYBOOK.md
├── requirements.txt
├── bd2027_pipeline.ipynb
└── docs/
    ├── methodology.md
    ├── results.md
    └── limitations.md
```

### Getting Started

Install dependencies with `pip install -r requirements.txt`, then open `bd2027_pipeline.ipynb` in Jupyter or Kaggle.

Obtain competition data from its official source; it is not included in this repository.

The original notebook is preserved as uploaded. The documentation summarizes its current outputs and does not claim an independent clean-environment rerun.

### Project Status

**Research and documentation in progress.**
