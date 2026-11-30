# Crop Yield Prediction — Agricultural Crop Yield in Indian States Dataset
An ML notebook, with a full 30-cell EDA,
two modelling pipelines (without EDA / after EDA with transformation) and
validation.
Training and results are the notebook's own baseline (same split, seed 42,
same preprocessing, same 15 models in each pipeline). Only the variable names
were renamed consistently throughout the notebook. No new
models were added and nothing in the training pipeline was changed.
- **Dataset:** Agricultural Crop Yield in Indian States Dataset — 19,652 rows used (19,689 as downloaded; 37 rows from 2020 dropped), 9 features, target `Yield` (continuous — this is a **regression** task)
- **Notebook:** `crop-yield-97.ipynb` (86 code cells, 0 markdown cells, executed, no errors)
- **Full report:** `REPORT.md`
## Results (verified, test set n=3,931, seed 42)
The "97% accuracy" in the title is in fact a test-set **R²** (not
classification accuracy): Gradient Boosting achieves it at R² 0.9782 with
EDA and 0.9793 without. R² here is flattered by one crop — Coconut averages
a Yield of 8,652 against an overall median of 1.03, and predicting the
per-crop mean alone already gives R² 0.8147. The best model's test MAE is
10.26, about ten times the median Yield, so read the R² with the MAE beside
it. See `REPORT.md` Section 8 for the full honest reading.
### With EDA (final pipeline — Yeo-Johnson PowerTransformer, Fertilizer dropped on VIF)
| Model | Test R² | Test Adj. R² | Test RMSE | Test MAE |
|---|---|---|---|---|
| Gradient Boost | **0.9782** | 0.9777 | 122.82 | 10.26 |
| Stacking Regressor | 0.9748 | 0.9742 | 132.05 | 9.25 |
| KNN | 0.9736 | 0.9730 | 134.99 | 9.22 |
| CatBoost | 0.9720 | 0.9714 | 139.01 | 10.83 |
| XGBoost | 0.9691 | 0.9684 | 146.17 | 10.76 |
| Decision Tree | 0.9618 | 0.9610 | 162.36 | 10.77 |
| Voting Regressor | 0.9557 | 0.9546 | 174.99 | 24.44 |
| Bagging Regressor | 0.9554 | 0.9544 | 175.50 | 20.80 |
| Random Forest | 0.9548 | 0.9537 | 176.72 | 15.33 |
| LGBM | 0.9479 | 0.9467 | 189.64 | 14.71 |
| AdaBoost | 0.9145 | 0.9125 | 243.09 | 21.95 |
| Ridge | 0.8187 | 0.8145 | 353.87 | 60.30 |
| Linear Regression | 0.8187 | 0.8145 | 353.87 | 60.31 |
| Lasso | 0.8185 | 0.8143 | 354.09 | 54.08 |
| ElasticNet | 0.7288 | 0.7225 | 432.82 | 70.41 |
### Without EDA (best: XGBoost 0.9825; KNN −0.2080 and Linear Regression 0.0002 without scaling)
| Model | Test R² | Test RMSE | Test MAE |
|---|---|---|---|
| XGBoost | **0.9825** | 109.88 | 8.76 |
| Stacking Regressor | 0.9815 | 113.02 | 7.78 |
| Random Forest | 0.9806 | 115.90 | 8.45 |
| Gradient Boost | 0.9793 | 119.63 | 10.77 |
| CatBoost | 0.9791 | 120.18 | 10.00 |
| Decision Tree | 0.9776 | 124.43 | 7.85 |
| KNN | −0.2080 | 913.55 | 148.27 |
| Linear Regression | 0.0002 | 831.08 | 143.44 |
5-fold CV (training set, with-EDA features): CatBoost R² 0.9749 ± 0.0070,
Random Forest 0.9710 ± 0.0099, Gradient Boost 0.9687 ± 0.0094, KNN 0.9500 ±
0.0234, XGBoost 0.9473 ± 0.0505, Linear Regression 0.8413 ± 0.0283.
Strongest feature by far: `Crop_Coconut` (importance 0.8559), then Pesticide
(0.0552) and Annual_Rainfall (0.0429).
## Graphs
![Test R² by model, with EDA](outputs/figures/model_r2_eda.png)
![Actual vs Predicted Yield, Gradient Boosting, test set n=3,931](outputs/figures/actual_vs_predicted.png)
![Top 15 feature importances, Gradient Boosting](outputs/figures/feature_importance.png)
![Yield distribution](outputs/figures/eda12_yield_distribution.png)
![Mean Yield by Crop](outputs/figures/eda14_yield_by_crop.png)
![Correlation heatmap](outputs/figures/eda11_correlation_heatmap.png)
## What's inside
- `crop-yield-97.ipynb` — clean notebook: 86 code cells only (0 markdown cells), 30 EDA code cells (EDA 1–EDA 30),
two pipelines (without EDA / after EDA + PowerTransformer), 15 models each, validation (5-fold CV, best-model diagnostics, feature importance, train–test gap)
- `data/crop_yield.csv` — dataset (19,689 rows as downloaded; 19,652 used)
- `outputs/figures/` — 29 PNG charts
- `outputs/tables/` — 21 CSV tables (model comparisons, CV, feature importance, dataset summary, …)
## How to run
```bash
cd 22-crop-yield-97
~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute \
crop-yield-97.ipynb \
--output crop-yield-97.ipynb \
--ExecutePreprocessor.timeout=900
```
Runs in about 5 minutes hardware; on this shared VM it took about
86 minutes under heavy contention — allow at least an hour on a busy machine.
It regenerates `outputs/figures/` and `outputs/tables/`.
