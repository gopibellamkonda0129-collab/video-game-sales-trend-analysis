# Experiments and Results

## Data
16,327 rows after dropping missing Year (1980-2020). Hit rate (>=1M): ~12.64%.

## EDA highlights
- Peak global sales around 2008-2009 (dataset coverage declines after 2016).
- Top genres: Action, Sports, Shooter.
- Top platforms: PS2, X360, PS3, Wii, DS.

## Hit model (test)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7131 | 0.2625 | 0.7015 | 0.3820 | 0.7922 |
| Random Forest | 0.7714 | 0.2868 | 0.5437 | 0.3755 | 0.7850 |
| Baseline (most frequent) | 0.8736 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |
