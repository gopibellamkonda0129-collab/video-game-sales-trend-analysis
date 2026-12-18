# Methodology

- Data: vgsales.csv (VGChartz/Kaggle). Missing Year rows dropped for time analysis.
- EDA: regional trends over time, genre/platform/publisher aggregations, regional share by genre.
- Model: Hit = Global_Sales >= 1.0M. Features: Platform/Genre/Publisher (grouped rare categories) + Year. Stratified 80/20 split.
- Models: Dummy baseline, Logistic Regression, Random Forest. Metrics: Accuracy, Precision, Recall, F1, ROC-AUC.
