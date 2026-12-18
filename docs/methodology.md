# Methodology

## 1. Research Objective

This project investigates whether 10 Hz NFL Combine tracking data can reveal athletic movement characteristics associated with regular-season NFL performance.

## 2. Data Processing

The analysis focuses on 510 prospects across five position groups and three draft classes.

The processing pipeline includes:
- Loading and auditing tracking and player-level data.
- Regularizing tracking observations to a 10 Hz frequency.
- Processing individual attempts before aggregating measurements at player level.
- Tracking missing values and creating missingness indicators.

## 3. Feature Engineering

The project extracts movement-related features from Combine tracking data.

A central feature is the Cut Efficiency Index (CEI), designed to measure speed retention following a directional change.

The analysis also reconstructs 40-yard dash times from tracking trajectories and compares them with official electronic Combine results.

## 4. Statistical Analysis

The project compares conventional athletic measurements with tracking-derived features.

Methods include:
- Spearman rank correlation.
- Partial correlation.
- Ridge regression.
- Permutation testing.
- Benjamini–Hochberg false discovery rate correction.

## 5. Model Evaluation

The analysis evaluates whether tracking-derived features provide additional information beyond conventional Combine measurements.

Model performance and feature relationships are examined across position groups.

## 6. Reproducibility

The original analysis notebook is preserved in the repository as `bd2027_pipeline.ipynb`.

Dependencies are documented separately in `requirements.txt`.
