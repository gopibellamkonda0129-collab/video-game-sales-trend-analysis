# Video Game Sales Trend Analysis

EDA and baseline ML on global video game sales (VGChartz) to identify hit-title patterns.

## Problem
Analyze global video game sales patterns and test whether a simple baseline model can flag hit titles (global sales >= 1M units).

## Approach
Cleaned VGChartz sales data, performed EDA by year/region/genre/platform/publisher, and trained baseline vs Logistic Regression vs Random Forest classifiers on an engineered hit label.

## Results (from executed run)
| Model | Accuracy | Precision | Recall | F1 | ROC_AUC |
| --- | --- | --- | --- | --- | --- |
| Logistic Regression | 0.7131 | 0.2625 | 0.7015 | 0.3820 | 0.7922 |
| Random Forest | 0.7714 | 0.2868 | 0.5437 | 0.3755 | 0.7850 |
| Baseline (most frequent) | 0.8736 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |

> Metrics are from the executed notebook run saved in `portfolio/reports/model_metrics.csv`. See the executed notebook for full outputs.

## Repository structure
- `portfolio/` — reproducible project package
  - `notebooks/video_game_sales_analysis.ipynb` — source notebook
  - `notebooks/video_game_sales_analysis.executed.ipynb` — executed notebook with outputs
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
jupyter nbconvert --to notebook --execute video_game_sales_analysis.ipynb --output video_game_sales_analysis.executed.ipynb
```

## Data
Kaggle VGChartz scrape (`gregorut/videogamesales`), local file `archive (8)/vgsales.csv` (16,598 rows; 16,327 after dropping missing Year). Dataset not redistributed in GitHub history; see portfolio README for source.

## Notes / limitations
- This is an academic/portfolio project; see `portfolio/docs/limitations.md` for full limitations.
- Original local working materials were kept locally but are excluded from GitHub to keep the repo clean.

## Author
**Gopi Bellamkonda**
