# Credit Card Fraud Detection (ML + PCA Features)

## Overview
Baseline fraud detection model on the Kaggle Credit Card Fraud Detection Dataset 2023 (PCA-transformed features). Built as a reproducible portfolio package.

## Research question
Can PCA-transformed transaction features and amount be used to detect fraudulent transactions?

## Dataset
- `creditcard_2023.csv` (568,630 rows, 31 columns: `id`, `V1`-`V28`, `Amount`, `Class`)
- **Large file (325MB):** kept locally; **do not commit raw CSV to Git**. Use `.gitignore` / download from source.
- A local raw CSV copy was used for execution; raw/large data files are excluded from GitHub.
- Source noted: Kaggle `nelgiriyewithana/credit-card-fraud-detection-dataset-2023`.
- Note: this 2023 dataset is balanced (284,315 legit / 284,315 fraud), unlike the classic imbalanced PCA credit-card dataset.

## Method
- Stratified 80/20 train-test split
- StandardScaler
- Models: most-frequent baseline, Logistic Regression
- Metrics: Accuracy, Precision, Recall, F1, ROC-AUC, confusion matrix

## Results (executed run)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Baseline (most frequent) | 0.5000 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |
| Logistic Regression | 0.9650 | 0.9772 | 0.9522 | 0.9645 | 0.9935 |

*Source: `portfolio/reports/model_metrics.csv`.*

## How to reproduce
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute fraud_detection.ipynb --output fraud_detection.executed.ipynb
```
Requires `creditcard_2023.csv` in the project root (local copy; not committed to GitHub). Download from the dataset source if needed.

## Limitations
- Balanced/cleaned dataset; real fraud is highly imbalanced and adversarial.
- PCA features limit interpretability.
- No time-based split or cost-sensitive thresholding.

## Authorship / attribution
- Original proposal/report materials were present locally; portfolio code/documentation was prepared by Gopi Bellamkonda.
- Author: **Gopi Bellamkonda**. See `CONTRIBUTION_STATEMENT.md`.
