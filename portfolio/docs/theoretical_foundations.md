# Theoretical Foundations

## Descriptive analytics
Aggregations and time-series plots summarize market trends but do not imply causation.

## Logistic Regression / Random Forest classification
Used for binary hit prediction. ROC-AUC measures ranking quality; precision/recall/F1 capture trade-offs under class imbalance.

## Leakage note
Regional sales components sum to global sales; using them to predict global hit would leak target information, so they were excluded from features.
