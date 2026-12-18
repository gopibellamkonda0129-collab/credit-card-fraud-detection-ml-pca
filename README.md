# Credit Card Fraud Detection with PCA Features

**Gopi Bellamkonda** · Academic data science portfolio project

Reproducible fraud-detection baseline on PCA-transformed transactions with imbalance-aware evaluation.

## Overview

This project validates the transaction schema and class balance, applies a stratified train/test split, and compares a majority baseline with Logistic Regression using fraud-focused metrics.

## Approach

- Verified schema, missing values, and class distribution before modeling.
- Trained Logistic Regression against a most-frequent baseline.
- Evaluated precision, recall, F1, ROC-AUC, confusion matrix, and ROC curve.

## Key results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.9650 | 0.9772 | 0.9522 | 0.9645 | 0.9935 |
| Baseline (most frequent) | 0.5000 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |

Metrics are reproduced from `portfolio/reports/model_metrics.csv`; full outputs are in the executed notebook.

## Repository layout

- `README.md` — project overview and reproduction steps
- `.gitignore` — excludes local raw data, notes, and generated files
- `portfolio/` — complete reproducible project package
  - `notebooks/` — source and executed notebooks
  - `docs/` — methodology, results, limitations, and references
  - `reports/` — metrics, figures, and run summary
  - `requirements.txt` — pinned analysis dependencies

## Reproduce

```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute fraud_detection.ipynb --output fraud_detection.executed.ipynb
```

## Data

Kaggle Credit Card Fraud Detection Dataset 2023. The large raw CSV and archive copies are retained locally and are not present in the current committed tree.

## Notes

PCA-transformed features limit direct feature interpretation; fraud-focused metrics are more informative than accuracy alone. Original local working materials are preserved outside Git; the committed tree is intentionally limited to documentation and reproducible code.

## Author

**Gopi Bellamkonda**
