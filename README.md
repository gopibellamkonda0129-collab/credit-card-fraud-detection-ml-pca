# Credit Card Fraud Detection (PCA Features)

Reproducible fraud-detection baseline on PCA-transformed credit card transactions with imbalanced-class evaluation.

## Problem
Detect fraudulent credit card transactions in a highly imbalanced dataset where features are PCA-transformed.

## Approach
Validated schema/class balance, ran stratified train/test split, and compared a majority baseline against Logistic Regression with fraud-focused metrics (precision/recall/F1/ROC-AUC) and confusion matrix/ROC plots.

## Results (from executed run)
| Model | Accuracy | Precision | Recall | F1 | ROC_AUC |
| --- | --- | --- | --- | --- | --- |
| Baseline (most frequent) | 0.5000 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |
| Logistic Regression | 0.9650 | 0.9772 | 0.9522 | 0.9645 | 0.9935 |

> Metrics are from the executed notebook run saved in `portfolio/reports/model_metrics.csv`. See the executed notebook for full outputs.

## Repository structure
- `portfolio/` — reproducible project package
  - `notebooks/fraud_detection.ipynb` — source notebook
  - `notebooks/fraud_detection.executed.ipynb` — executed notebook with outputs
  - `reports/` — metrics, summaries, and figures
  - `docs/` — methodology, results, limitations, references, data dictionary
  - `README.md` — detailed portfolio documentation
  - `CONTRIBUTION_STATEMENT.md` — authorship statement
- `README.md` — this file
- `LICENSE` — MIT license

## How to run
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute fraud_detection.ipynb --output fraud_detection.executed.ipynb
```

## Data
Kaggle Credit Card Fraud Detection Dataset 2023 (`nidula/elgiriyewithana`). Local raw CSV (~568k rows, 31 cols) was kept local and not pushed as raw CSV; zipped copy was previously handled with LFS per project workflow. See portfolio README for source/licensing notes.

## Notes / limitations
- This is an academic/portfolio project; see `portfolio/docs/limitations.md` for full limitations.
- Original local working materials were kept locally but are excluded from GitHub to keep the repo clean.

## Author
**Gopi Bellamkonda**
