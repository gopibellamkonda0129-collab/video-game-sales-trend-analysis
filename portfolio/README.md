# Video Game Sales Trend Analysis

## Overview
Exploratory analysis of global video game sales (VGChartz/Kaggle dataset) by year, region, genre, platform, and publisher, plus a baseline exploratory model predicting "hit" titles (Global_Sales >= 1M).

## Research question
How have video game sales trends evolved by genre/platform/publisher/region, and can metadata predict hit titles?

## Dataset
- `vgsales.csv` (16,598 rows; 16,327 after dropping missing Year). Local copy used during execution; raw data not committed to GitHub.
- Columns: Rank, Name, Platform, Year, Genre, Publisher, NA/EU/JP/Other/Global_Sales
- Source noted: Kaggle gregorut/videogamesales (VGChartz scrape)

## Key findings (from executed analysis)
- Sales peak around 2008–2009 in this dataset; post-2016 coverage is sparse.
- Top genres by global sales: Action, Sports, Shooter.
- Top platforms: PS2, X360, PS3, Wii, DS.
- Regional preferences differ (e.g., Role-Playing has larger JP share).

## Exploratory hit model (Hit = Global_Sales >= 1M, ~12.6% positives)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7131 | 0.2625 | 0.7015 | 0.3820 | 0.7922 |
| Random Forest | 0.7714 | 0.2868 | 0.5437 | 0.3755 | 0.7850 |
| Baseline (most frequent) | 0.8736 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |

## How to reproduce
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute video_game_sales_analysis.ipynb --output video_game_sales_analysis.executed.ipynb
```

## Limitations
- Historical scrape; incomplete recent years.
- No marketing/review/budget features; metadata-only prediction is limited.
- Hit threshold arbitrary.

## Authorship / attribution
- Original proposal/report materials were present locally; portfolio code/documentation was prepared by Gopi Bellamkonda.
- Author: **Gopi Bellamkonda**. See `CONTRIBUTION_STATEMENT.md`.
