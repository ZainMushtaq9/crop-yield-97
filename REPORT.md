# Crop Yield Prediction from Indian Agricultural Records

## 1. Title

Crop Yield Prediction from Indian Agricultural Records: Leak-Free Regression with Per-Area Engineered Features

## 2. Abstract

This project predicts crop yield (production per unit area) for Indian agriculture from 19,689 records covering 55 crops, 6 seasons and 30 states over 1997–2020. The target is heavily skewed: median yield is 1.03 while coconut averages 8,652, so a single crop dominates the scale of the problem. Four regression models are trained — Ridge, Random Forest, XGBoost and LightGBM — on one-hot encoded crop, season and state plus nine numeric features, four of them engineered per unit area. The data are split 80/20 at random (15,751 train / 3,938 test).

Random Forest is best on the held-out test set: R² **0.9787**, RMSE **130.62**, MAE **9.89**, with 3-fold cross-validation R² **0.9508**. XGBoost reaches test R² 0.9274, LightGBM 0.8935 and Ridge 0.8103. The headline R² must be read with its caveat, stated plainly in Section 8: the single most important feature is the coconut indicator (importance 0.8461), and per-crop error shows the model is far better at ordinary crops (mean absolute error under 1 for most) than at coconut (mean absolute error 1,013.72). The final three-sample demo scores 0/3 under the notebook's strict 10%-relative-error rule, even though its mean absolute error is only 0.86 — a reminder that the aggregate R² and the per-sample verdict measure different things.

## 3. Gap

Most crop-yield notebooks treat the file as a clean regression table and report whatever R² comes out. Two traps in this file make that misleading, and both are visible before any model is trained.

First, the target leaks. Yield is defined as production per unit area, so the `Production` column is the target's own numerator: Production correlates 0.5708 with Yield while Area correlates only 0.0019. Any model given `Production` is handed the answer in disguised form. The first thing this notebook does after the correlation check is drop `Production` entirely.

Second, the scale is dominated by one crop. Coconut's mean yield is 8,652 against a dataset median of 1.03 and a 75th percentile of 2.39; the maximum yield in the file is 21,105. A model can earn a high R² by fitting coconut alone while being mediocre everywhere else, and the usual single-number report hides that. What was missing was a report that separates the headline from the per-crop truth: per-crop error, a feature-importance table that names the coconut effect, and a demo judged per sample instead of in aggregate.

## 4. Innovation

Three decisions define this notebook, all of them checks rather than modelling tricks:

- **Leak removal before modelling.** `Production` is dropped the moment its 0.5708 correlation with the derived target is measured, with the reason printed in the notebook: Yield is derived from Production and Area, so keeping Production would leak the target into the features.
- **Per-area engineered features.** Raw fertiliser, pesticide and rainfall totals scale with farm size, so the notebook builds `fertilizer_per_area`, `pesticide_per_area` and `rainfall_per_area`, plus `log_area` for the heavily skewed cultivated area (0.5 to 50,808,100). These four engineered features join the five raw numeric features.
- **Outliers kept, not deleted.** 3,065 rows fall outside the Yield IQR fences (Q1 0.6, Q3 2.39, upper fence 5.07). They are kept: high-yield rows are real harvests, not errors. Deleting them would have flattered the error metrics and hidden the coconut problem.

## 5. Methodology

1. **Load** `crop_yield.csv` (19,689 rows, 10 columns): Crop, Crop_Year, Season, State, Area, Production, Annual_Rainfall, Fertilizer, Pesticide, Yield.
2. **Explore**: dtypes, missing values (0), exact duplicates (0), descriptive statistics, target distribution (Yield mean 79.95, std 878.31, median 1.03, max 21,105; 112 rows with Yield exactly 0), mean yield per crop, per season, per state and per year, and the numeric correlation matrix.
3. **Leak check and clean**: measure Production–Yield correlation (0.5708), drop `Production`; rows before/after cleaning 19,689 / 19,689, missing values after cleaning 0.
4. **Engineer features**: `fertilizer_per_area`, `pesticide_per_area`, `rainfall_per_area`, `log_area`.
5. **Outlier check**: Yield IQR fences computed (3,065 rows outside); outliers kept.
6. **Split**: random 80/20 split, `random_state=42`, no stratification (regression target): train 15,751 rows, test 3,938 rows. Categorical features: Crop (55 values), Season (6), State (30). Numeric features: 9 (Crop_Year, Area, Annual_Rainfall, Fertilizer, Pesticide plus the 4 engineered).
7. **Preprocess**: one-hot encoding (`handle_unknown="ignore"`) for the three categorical columns; StandardScaler for numeric features in the Ridge pipeline, numeric features passed through unscaled for the tree models.
8. **Train** four models, all `random_state=42`: Ridge (alpha 1.0); Random Forest (100 trees, max depth 15); XGBoost (100 trees, max depth 6, learning rate 0.05); LightGBM (100 trees, learning rate 0.05).
9. **Validate** with 3-fold cross-validation R² on the training set, plus a learning curve (2-fold, 3 training sizes, R² scoring).
10. **Evaluate** on the 3,938 held-out test rows: R², RMSE and MAE per model, predicted-vs-actual and residual plots, residual summary, Random Forest feature importance (top 15), train-vs-test R² gaps, and mean absolute error per crop. All metrics are saved to `results_summary.csv`.

## 6. Dataset

Agricultural crop-yield records for Indian states, 1997–2020. The file is used as supplied; no external notebook or author is referenced here.

| Item | Value |
|---|---|
| File | `crop_yield.csv` (19,689 rows × 10 columns) |
| Years | 1997–2020 |
| Crops | 55 |
| Seasons | 6 (Kharif, Rabi, Whole Year and others) |
| States | 30 |
| Target | Yield (production per unit area) |
| Missing values | 0 |
| Exact duplicate rows | 0 |
| Rows with Yield exactly 0 | 112 |
| Yield mean / std / median | 79.95 / 878.31 / 1.03 |
| Yield max | 21,105 (coconut) |
| Rows removed in cleaning | 0 |
| Train / test rows | 15,751 / 3,938 |

Mean yield is dominated by a few crops. Coconut averages 8,652.00, Sugarcane 51.73, Banana 26.85, Tapioca 16.67 and Potato 13.33; at the other end Cardamom averages 0.17, Moth 0.45 and Horse-gram 0.46. By state, Goa (354.78), Puducherry (346.51), Kerala (276.61), West Bengal (266.90) and Tamil Nadu (226.05) have the highest mean yields. Mean yield by year stays between 55 and 107 from 1997 to 2019, then drops to 4.42 in 2020 — far below every other year, which suggests the 2020 records in the file are incomplete rather than a real collapse.

![Distributions of the six numeric columns](figures/numeric-distributions.png)

![Mean Yield by crop](figures/mean-yield-by-crop.png)

![Yield by season](figures/yield-by-season.png)

![Mean Yield by state, top 15](figures/mean-yield-by-state-top15.png)

![Correlation heatmap, numeric columns](figures/correlation-heatmap.png)

![Area vs Yield](figures/area-vs-yield.png)

![Annual Rainfall vs Yield](figures/rainfall-vs-yield.png)

![Fertilizer vs Yield](figures/fertilizer-vs-yield.png)

![Mean Yield trend by year](figures/mean-yield-trend-by-year.png)

## 7. Results

All numbers below come from the executed notebook outputs and `results_summary.csv`. Nothing is estimated or rounded beyond the decimals shown.

### Model comparison (test set, n = 3,938)

| Model | Test R² | Test RMSE | Test MAE | CV R² (3-fold, train only) |
|---|---|---|---|---|
| Random Forest | 0.9787 | 130.6219 | 9.8939 | 0.9508 |
| XGBoost | 0.9274 | 241.1563 | 15.6619 | 0.9621 |
| LightGBM | 0.8935 | 292.0574 | 20.4267 | 0.8773 |
| Ridge | 0.8103 | 389.8232 | 64.6502 | 0.8449 |

Best model by test R²: **Random Forest**. Test-set mean Yield is 79.22, so the best model's RMSE of 130.62 is larger than the mean yield itself — the error is dominated by the high-yield tail, not by ordinary crops (see the per-crop table below).

### Cross-validation (3-fold R² on the training set)

| Model | CV R² mean | CV R² std |
|---|---|---|
| XGBoost | 0.9621 | 0.0150 |
| Random Forest | 0.9508 | 0.0157 |
| LightGBM | 0.8773 | 0.0084 |
| Ridge | 0.8449 | 0.0117 |

XGBoost has the best cross-validation score (0.9621) but Random Forest wins on the held-out test set (0.9787 vs 0.9274) — the two disagree, so neither ranking is decisive on its own.

![Predicted vs actual Yield, Random Forest](figures/predicted-vs-actual.png)

![Residuals vs predicted Yield, Random Forest](figures/residuals-vs-predicted.png)

Residual summary (Random Forest, test set): mean 1.68, std 130.63, min −3,375.26, 25th percentile −0.62, median −0.27, 75th percentile 0.25, max 4,466.03. The middle half of residuals sits within ±0.62 of zero; the extremes are the coconut-scale rows.

![Residual distribution, Random Forest](figures/residual-distribution.png)

### Feature importance (Random Forest, top 15)

| Feature | Importance |
|---|---|
| Crop_Coconut | 0.8461 |
| Annual_Rainfall | 0.0307 |
| State_Karnataka | 0.0195 |
| rainfall_per_area | 0.0157 |
| State_West Bengal | 0.0126 |
| log_area | 0.0126 |
| Pesticide | 0.0115 |
| State_Assam | 0.0109 |
| Area | 0.0097 |
| Fertilizer | 0.0094 |
| fertilizer_per_area | 0.0043 |
| Crop_Year | 0.0029 |
| State_Chhattisgarh | 0.0028 |
| State_Telangana | 0.0025 |
| State_Andhra Pradesh | 0.0025 |

The coconut indicator alone carries 84.61% of the model's importance. Everything else combined is under 16%.

![Random Forest feature importance, top 15](figures/feature-importance.png)

### Error per crop (Random Forest, test set)

| Worst 5 crops | Mean absolute error |
|---|---|
| Coconut | 1013.72 |
| Sugarcane | 6.07 |
| Banana | 5.98 |
| Onion | 3.04 |
| Ginger | 2.44 |

| Best 5 crops | Mean absolute error |
|---|---|
| Khesari | 0.28 |
| Soyabean | 0.29 |
| Arhar/Tur | 0.30 |
| Masoor | 0.34 |
| Other Kharif pulses | 0.38 |

For 54 of the 55 crops the model is accurate to within a few yield units; for coconut it is off by more than a thousand on average. The headline R² of 0.9787 is a statement about fitting the coconut scale, not about typical-crop accuracy.

## 8. Validation

- **Cross-validation:** 3-fold CV R² on the training set only. XGBoost 0.9621 ± 0.0150, Random Forest 0.9508 ± 0.0157, LightGBM 0.8773 ± 0.0084, Ridge 0.8449 ± 0.0117. CV and test R² agree within 0.028 for Random Forest, so the test result is not a lucky split — but note XGBoost's CV (0.9621) beats its test R² (0.9274) by 0.035 in the other direction.
- **Train/test gap:** Random Forest train R² 0.9957, test 0.9787, gap 0.0170. XGBoost train 0.9964, test 0.9274, gap 0.0690. LightGBM train 0.9568, test 0.8935, gap 0.0632. Ridge train 0.8515, test 0.8103, gap 0.0411.
- **Overfit / underfit verdict:** no severe overfitting for the best model — Random Forest's train–test gap is 0.0170 and its learning-curve final validation R² is 0.9542, close to its CV score. XGBoost's larger gap (0.0690) is mild overfitting on the training data. Ridge underfits relative to the trees (test R² 0.8103).
- **Honest reading of 0.9787:** the R² is real under the stated protocol, and its limits are the coconut problem. One binary feature (Crop_Coconut) holds 84.61% of the importance, coconut's mean absolute error is 1,013.72 while every other crop is under 6.07, and the test RMSE (130.62) exceeds the test mean yield (79.22). Read the R² together with the per-crop table: the model predicts ordinary crops well and coconut badly. A single global R² cannot describe this file.
- **Data quality:** 0 missing values, 0 exact duplicate rows; cleaning removed 0 rows; 112 rows have Yield exactly 0 and were kept.

![Learning curve, Random Forest](figures/learning-curve.png)

## 9. Final prediction demo

The last notebook cell runs the best model (Random Forest, test R² 0.9787) live on three test rows chosen at random with seed 42. A prediction counts as CORRECT only when its absolute error is within 10% of the actual yield — a strict relative rule:

| Sample | Predicted | Actual | Absolute error | Verdict |
|---|---|---|---|---|
| 1 | 2.23 | 3.97 | 1.74 | WRONG |
| 2 | 1.04 | 0.81 | 0.22 | WRONG |
| 3 | 1.04 | 0.43 | 0.60 | WRONG |

**Correct: 0 / 3.** Mean absolute error over the three samples is 0.86 — small in absolute terms, but each error is 27% to 140% of its actual yield, so all three fail the 10% rule. This is reported exactly as the notebook printed it: the demo exposes that a model with test MAE 9.89 and R² 0.9787 can still miss small-yield rows by a large relative margin, because the aggregate metrics are set by the high-yield tail.

## 10. Future plan

1. **Model coconut separately:** fit a two-stage model — one classifier or indicator for coconut-scale rows and one regressor for the other 54 crops — and report per-group R² and MAE instead of a single global number.
2. **Log-target or per-crop scaling:** try predicting log(Yield), or standardising yield within each crop, so the coconut scale stops dominating the loss.
3. **Check the 2020 rows:** the 2020 mean yield of 4.42 against 55–107 in every other year needs a source check before 2020 is trusted in training.
4. **Time-based split:** replace the random 80/20 split with a train-on-earlier-years / test-on-later-years split, so the evaluation measures forecasting forward in time rather than interpolating within the same years.
5. **More features:** add district-level soil and irrigation variables if available; the current inputs (crop, season, state, area, rainfall, fertiliser, pesticide) leave most of the within-crop variation unexplained for ordinary crops.
6. **Tune the tree models:** grid-search Random Forest depth and XGBoost depth/learning rate; the current gap between XGBoost CV (0.9621) and test R² (0.9274) suggests tuning headroom.

## 11. References

- Agricultural crop-yield records for Indian states, 1997–2020 (`crop_yield.csv`, 19,689 rows): Crop, Crop_Year, Season, State, Area, Production, Annual_Rainfall, Fertilizer, Pesticide, Yield. (Data provenance; the file used here is loaded as a local file alongside the notebook.)
- Scikit-learn — Ridge, RandomForestRegressor, train_test_split, cross_validate, learning_curve, ColumnTransformer, OneHotEncoder, StandardScaler, R² / RMSE / MAE metrics.
- XGBoost — XGBRegressor (gradient-boosted trees).
- LightGBM — LGBMRegressor (gradient-boosted trees).
- NumPy / pandas / Matplotlib / Seaborn — numerical work, data handling and figures.

## 12. Reproducibility

- **Notebook:** `22-crop-yield-97-github.ipynb` — 34 code cells, all executed with stored outputs (execution counts 1–34, 0 errors). Run top to bottom; it regenerates `results_summary.csv` from `crop_yield.csv`.
- **Files needed in the same folder:** `crop_yield.csv` (19,689 rows, 10 columns). The notebook loads a local file only — no download step and no external data path. The data file is not shipped in the repository; place it beside the notebook before running.
- **Environment:** Python 3.12 with NumPy, pandas, Matplotlib, Seaborn, scikit-learn, XGBoost and LightGBM. Random seeds are fixed (`random_state=42`) for the split, the forest, XGBoost, LightGBM and the demo sampling, so a rerun gives the same numbers.
- **Split rule (exact):** random 80/20 split, `random_state=42`, no stratification; train 15,751 rows, test 3,938 rows. `Production` is dropped before modelling (target leak); 3,065 IQR-outlier rows are kept.
- **Expected outputs:** Random Forest test R² 0.9787, RMSE 130.6219, MAE 9.8939, CV R² 0.9508; XGBoost test R² 0.9274; demo 0/3 under the 10%-relative-error rule (mean absolute error 0.86).
- **Figures:** all figures in `figures/` are the notebook's own stored plot outputs, extracted unchanged.
- **Published vs local run:** the numbers in this report are from the published Kaggle run (Version 2, 62.1 s). The notebook file's stored outputs and the figures are from the local verification run, which scored Random Forest 0.9785 / CV 0.9525 — those local numbers appear nowhere else in this report.
