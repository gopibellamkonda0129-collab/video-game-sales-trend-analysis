# Video Game Sales Trend Analysis

**Gopi Bellamkonda** · Academic data science portfolio project

Exploratory analysis and baseline classification of global video game sales to identify patterns associated with hit titles.

## Overview

This project cleans the VGChartz sales dataset, examines sales by year, region, genre, platform, and publisher, and tests whether a simple model can flag titles with global sales of at least one million units.

## Approach

- Cleaned and validated the sales table and engineered a hit-title label.
- Compared a majority-class baseline with Logistic Regression and Random Forest classifiers.
- Reported precision, recall, F1, and ROC-AUC because the hit label is imbalanced.

## Key results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.7131 | 0.2625 | 0.7015 | 0.3820 | 0.7922 |
| Random Forest | 0.7714 | 0.2868 | 0.5437 | 0.3755 | 0.7850 |
| Baseline (most frequent) | 0.8736 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |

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
jupyter nbconvert --to notebook --execute video_game_sales_analysis.ipynb --output video_game_sales_analysis.executed.ipynb
```

## Data

Kaggle VGChartz video game sales dataset. The raw CSV is retained locally and is not present in the current committed tree.

## Notes

Post-2016 coverage is sparse, and recall-focused hit detection should be interpreted in that context. Original local working materials are preserved outside Git; the committed tree is intentionally limited to documentation and reproducible code.

## Author

**Gopi Bellamkonda**
