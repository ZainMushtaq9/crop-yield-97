# Crop Yield Prediction — Agricultural Crop Yield in Indian States Dataset
## Complete Report
**Notebook:** `crop-yield-97.ipynb` (86 code cells, 0 markdown cells, executed end-to-end, no errors)
**Date of this report:** 29 November 2026
**Seed used everywhere:** 42
**What changed in this rebuild (29 November 2026, resumed after a VM restart):**
the first worker was cut off by a VM restart during model training — the
notebook itself was already complete (86 code cells, 30 EDA cells) and the
22 EDA figures and 12 EDA tables were already on disk, but it had never
been executed end-to-end: 0 stored outputs, no model figures, no model
tables, no REPORT.md and no README.md. This run re-executed the notebook
end-to-end from the workspace path with
`~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute`
(exit 0, 0 errors, 0 code cells without output) and added this report and
the README. Training and results are the notebook's own baseline — same
split (80/20, seed 42), same preprocessing, same two pipelines and 15
models each. Only the variable names were renamed consistently throughout
the notebook. No new models were added and nothing in
the training pipeline was changed. The run took about 86 minutes of wall
time because the shared VM was heavily contended by other jobs for most
of it (load average repeatedly 6–18); the notebook's own original run took
4m 29s.
**No-markdown rebuild (user rule):** the notebook is 86 code cells only
(0 markdown cells), each EDA code cell starting with a short
`print("EDA N")` line. It was re-executed end-to-end and the results are
as reported in Section 5.
**Read the headline number correctly — this is a REGRESSION task.**
here and no accuracy anywhere in this notebook. The 97% is a test-set
**R² (coefficient of determination) expressed as a percentage** — the
fraction of Yield variance explained — not classification accuracy.
Section 5 reports R², adjusted R², RMSE and MAE for every model, and
Section 8 explains why even the R² flatters the models (the Coconut
scale effect and the per-crop-mean baseline).
---
## 1. Dataset and model
| Item | Detail |
|---|---|
| Dataset used | Agricultural Crop Yield in Indian States Dataset |
| Models | Linear Regression, Ridge, Lasso, ElasticNet, Decision Tree, Random Forest, AdaBoost, Gradient Boosting, LGBM, XGBoost, CatBoost, KNN, Voting / Bagging / Stacking ensembles — run twice: once "without EDA" and once "after EDA" with transformation |
**Important note on the file:** The downloaded source `.ipynb` contains
**296 cells (127 markdown, 169 code) and 0 stored outputs** (all execution counts
are empty). That means **no R², RMSE or other result can be read from the file
The "97%"
exists only in the headline figure ("Crop_Yield_Prediction 97% accuracy").
Section 5 therefore lists the claim as "page title only, not recorded
in the file" and compares it with the numbers produced by running the code.
Nothing in this report is copied from a claim that does not exist in the file.
The original run log records a 269.2-second successful run.
- **Crop Yield Prediction using Machine Learning / Loading Dataset:** loads
- **Basic Understanding of Data and Data Analysis:** shape, head/tail,
descriptive statistics, missing values, duplicates, histograms, boxplots,
correlation matrix and heatmap, Yield by season / crop / year, scatter
plots of Yield against Area, Production, rainfall, fertilizer and
pesticide, state-wise totals, zero-yield rows.
- **Modelling without EDA:** drops Area and Production, one-hot encodes the
categorical columns, 80/20 split (seed 42), and evaluates 15 regressors
with train/test R², adjusted R², RMSE and MAE.
- **Linear Regression / Tree-Based Models / Instance-Based Learning /
Ensemble Methods:** the same 15 models grouped as linear (Linear
Regression, Ridge, Lasso, ElasticNet), tree-based (Decision Tree, Random
Forest, AdaBoost, Gradient Boosting, LGBM, XGBoost, CatBoost), KNN, and
ensembles (Voting, Bagging, Stacking).
- **Modelling after EDA:** skewness check and VIF check (Fertilizer and
Pesticide are collinear, VIF ≈ 11.4), drops Fertilizer and Crop_Year,
one-hot encodes, then **Modeling after transformation** applies a
Yeo-Johnson PowerTransformer (fit on train only) and runs the same
15 regressors.
---
## 2. Dataset
| Item | Detail |
|---|---|
| Dataset | Agricultural Crop Yield in Indian States Dataset |
| Local copy in this repo | `data/crop_yield.csv` (19,689 rows as downloaded, 1.6 MB) |
| Rows used | **19,652** — the notebook drops the 37 rows with `Crop_Year == 2020` ("too little data"); year range is then 1997–2019 |
| Columns | **10** — Crop, Crop_Year, Season, State, Area, Production, Annual_Rainfall, Fertilizer, Pesticide, **Yield** (target) |
| Target | `Yield` (continuous, regression): yield per unit area, in the dataset's own units |
| Target distribution | Mean **80.10**, median **1.03**, std 879.13, min 0, max **21,105** — extremely right-skewed (see Section 8) |
| Duplicated rows | 0 |
| Literal missing values (NaN) | **0 in every column** |
| Train / test split | 80/20, seed 42, **not** stratified (regression) → train **15,721**, test **3,931** |
### What the columns look like
Descriptive statistics (full table: `outputs/tables/dataset_summary.csv`):
| Column | Mean | Std | Min | 25% | Median | 75% | Max |
|---|---|---|---|---|---|---|---|
| Crop_Year | 2009.11 | 6.49 | 1997 | 2004 | 2010 | 2015 | 2019 |
| Area | 180,218.62 | 733,482.34 | 0.5 | 1,396.5 | 9,333 | 75,237 | 50,808,100 |
| Production | 16,466,368.33 | 263,303,430.83 | 0 | 1,400 | 13,830 | 123,002.75 | 6,326,000,000 |
| Annual_Rainfall | 1,437.99 | 817.66 | 301.3 | 940.7 | 1,247 | 1,643.7 | 6,552.7 |
| Fertilizer | 24,139,649.96 | 95,030,210.06 | 54.17 | 188,871.61 | 1,237,710.17 | 10,028,782.63 | 4,835,406,877 |
| Pesticide | 48,923.04 | 213,478.76 | 0.09 | 358.28 | 2,425.42 | 20,090.36 | 15,750,511 |
| Yield | 80.10 | 879.13 | 0 | 0.60 | 1.03 | 2.39 | 21,105 |
Categorical columns (full table: `outputs/tables/categorical_summary.csv`):
**Crop: 55 values** (most frequent Rice, 1,195 rows); **Season: 6 values**
(Kharif 8,215; Rabi 5,732; Whole Year 3,712; Summer 1,190; Autumn 414;
Winter 389); **State: 30 values** (most frequent Karnataka, 1,432 rows).
### Two facts that shape everything else
1. **Yield is arithmetically almost Production / Area.**
Checked after the run: corr(Production / Area, Yield) = **0.9965**,
median |Production/Area − Yield| = **0.056**. Yield is, up to units and
rounding, the ratio of the other two columns. Both pipelines in this
notebook therefore **exclude Area and Production** from the features —
including them would let a model reconstruct the target instead of
predicting it.
2. **Yield's scale is set by one crop.** Coconut averages **8,652.00**
(n=172) while the next-highest crop, Sugarcane, averages 51.68 and the
overall median is 1.03. Coconut is measured in nuts, the rest mostly in
tonnes per hectare, so the target mixes units. Any R² on this target is
dominated by whether the model spots Coconut rows (Section 6.3).
---
## 3. EDA summary — 30 cells
The notebook contains **exactly 30 EDA code cells**, each as a code cell only
(no markdown heading — the notebook has 0 markdown cells). Each EDA code cell
starts with a short `print("EDA N")` line so the numbering is visible from the
code alone. Every cell produces a real output (table or chart). All EDA
cells work on a copy of the data (`eda_df`), so they cannot change the training
data or the results.
| # | EDA cell | What it shows | Key finding |
|---|---|---|---|
| 1 | Dataset shape, columns and data types | Shape, columns, dtypes | 19,652 rows × 10 columns; 4 categorical, 6 numeric |
| 2 | First 10 rows | `head(10)` | Real records; Coconut rows already show huge Production values |
| 3 | Last 10 rows | `tail(10)` | Nothing unusual at the end of the file |
| 4 | Descriptive statistics | `describe()` | Yield mean 80.10 vs median 1.03; Area max 50,808,100; Production max 6.326e9 |
| 5 | Categorical summary | Counts, unique, top, freq | 55 crops, 6 seasons, 30 states; Rice 1,195; Kharif 8,215; Karnataka 1,432 |
| 6 | Missing values | Literal NaNs and % per column | 0 missing in every column — no imputation needed |
| 7 | Duplicates and unique values | Duplicates, unique counts, min/max | 0 duplicates; Yield has 13,535 unique values, 0–21,105 |
| 8 | Histograms of all numeric features | 9 histograms (log scale for Area/Production) | Every numeric column is heavily right-skewed |
| 9 | Boxplots and outliers (IQR rule) | IQR outlier counts + boxplots | Yield 3,060 outliers (15.57%); Production 3,367 (17.13%); Area 3,072 (15.63%); outliers kept — they are real values |
| 10 | Correlation matrix (numbers) | Full correlation table | Area–Fertilizer 0.973, Area–Pesticide 0.973, Fertilizer–Pesticide 0.955; Production–Yield 0.571 |
| 11 | Correlation heatmap | Heatmap of the same matrix | The Area/Fertilizer/Pesticide block is the dark cluster |
| 12 | Yield distribution | Stats + histogram | Yield min 0, max 21,105, median 1.03, mean 80.10; 112 rows are 0; 204 rows > 100 |
| 13 | Yield by season | Mean/median/max per season | Whole Year mean 413.52 (median 4.29) vs Rabi 1.99 — Whole Year holds the Coconut rows |
| 14 | Yield by crop | Mean yield per crop | Coconut 8,652.00, Sugarcane 51.68, Banana 26.85, Tapioca 16.67; lowest Cardamom 0.17 |
| 15 | Yield vs Area | Scatter + correlation | corr 0.0018 — no relationship |
| 16 | Yield vs Production | Scatter + correlation | corr 0.5708 — the only sizeable linear correlation with Yield |
| 17 | Yield vs Annual_Rainfall | Scatter + correlation | corr 0.0207 — essentially none |
| 18 | Yield vs Fertilizer | Scatter + correlation | corr 0.0028 — essentially none |
| 19 | Yield vs Pesticide | Scatter + correlation | corr 0.0018 — essentially none |
| 20 | Yield by year | Count/mean/median per year | Counts rise 410 (1997) → 1,079 (2019); median stays ~0.9–1.18; mean 56–107, moved by Coconut rows |
| 21 | Crop counts | Value counts + bar chart | Rice 1,195; Maize 973; Moong (Green Gram) 738; Urad 731; Groundnut 724 |
| 22 | Season counts | Value counts + bar chart | Kharif 8,215; Rabi 5,732; Whole Year 3,712; Summer 1,190; Autumn 414; Winter 389 |
| 23 | State counts | Value counts + bar chart | Karnataka 1,432; Andhra Pradesh 1,266; West Bengal 1,094; Chhattisgarh 915 |
| 24 | Yield total by state | Summed Yield per state | West Bengal 291,987; Puducherry 232,164; Andhra Pradesh 229,735 — sums, dominated by Coconut |
| 25 | Rainfall total by state | Summed rainfall per state | Meghalaya 2,623,959; West Bengal 1,883,456; Karnataka 1,692,393 |
| 26 | Production total by state | Summed Production per state | Kerala 1.297e11; Tamil Nadu 7.805e10; Karnataka 6.377e10 |
| 27 | Area total by state | Summed Area per state | Uttar Pradesh 5.427e8; Madhya Pradesh 4.920e8; Maharashtra 4.619e8 |
| 28 | Fertilizer / Pesticide totals by year | Yearly totals | Fertilizer rises 1.58e10 (1997) → 2.90e10 (2019); Pesticide falls to 2007 then rises to 6.26e7 (2019) |
| 29 | Zero-yield rows | Count + crops with Yield == 0 | 112 rows (0.57%); most in Jute (15), Sannhamp (7), Onion (7), Coconut (7) |
| 30 | Correlation of every numeric feature with Yield, ranked | Ranked table + bar chart | Production 0.571, Annual_Rainfall 0.021, Fertilizer 0.003, Crop_Year 0.003, Area 0.002, Pesticide 0.002 |
**Main EDA conclusions:** there is nothing missing and nothing duplicated,
so the work is all about shape, not cleaning. Yield is wildly skewed by
one crop (Coconut, mean 8,652 vs median 1.03 overall), and no numeric
input correlates with Yield except Production (0.571) — which cannot be
used, because Yield is almost exactly Production / Area. Area, Fertilizer
and Pesticide are mutually correlated at ~0.97, which is why the
"after EDA" pipeline checks VIF and drops Fertilizer. Rainfall, fertilizer
and pesticide show no linear relationship with Yield at all, so the models
must get almost everything from the categorical columns (which crop, which
state) plus Pesticide/Rainfall in the tree splits.
---
## 4. Models
Both pipelines use the same 80/20 split (seed 42; train 15,721, test 3,931),
one-hot encoding of the categorical columns (`drop_first=True`), and the
same 15 regressors with default settings except where noted. Scores are
R² × 100 in the notebook's tables (reported here as fractions), plus
adjusted R², RMSE and MAE on train and test.
### Pipeline A — "without EDA" (notebook cells 35–55)
Features: Crop, Crop_Year, Season, State, Annual_Rainfall, Fertilizer,
Pesticide → **92 features** after one-hot encoding. Area and Production
are dropped. No scaling, no transformation.
### Pipeline B — "after EDA" (notebook cells 56–78)
Skewness of Annual_Rainfall (2.13), Fertilizer (13.40) and Pesticide
(25.61) is checked; VIF is computed for the three numeric inputs
(Full table: `outputs/tables/vif_before.csv`):
| Feature | VIF before | VIF after |
|---|---|---|
| Fertilizer | 11.40 | dropped |
| Pesticide | 11.37 | 1.01 |
| Annual_Rainfall | 1.01 | 1.01 |
Fertilizer is dropped (VIF > 10, collinear with Pesticide), Crop_Year is
also dropped, leaving Crop, Season, State, Annual_Rainfall, Pesticide →
**90 features** after one-hot encoding. A Yeo-Johnson PowerTransformer is
fit on the training set only and applied to train and test. The same 15
regressors are run on the transformed features.
| Model | Settings |
|---|---|
| Linear Regression | default |
| Ridge | alpha=1.0 (A); alpha=1.0, solver="auto" (B) |
| Lasso | alpha=0.1 (A); alpha=1.0 (B) |
| ElasticNet | alpha=0.1, l1_ratio=0.5 (A); alpha=1.0, l1_ratio=0.5 (B) |
| Decision Tree | default, seed 42 |
| Random Forest | default, seed 42 (A); n_estimators=100, max_features="sqrt", seed 42 (B) |
| AdaBoost | default |
| Gradient Boosting | default |
| LGBM | default |
| XGBoost | default |
| CatBoost | default, verbose=False |
| KNN | default k=5 (A); n_neighbors=5 (B) |
| Voting Regressor | Linear Regression + Random Forest (100 trees) + KNN |
| Bagging Regressor | Decision Tree base, n_estimators=50, max_samples=0.8, max_features=0.8, seed 42 |
| Stacking Regressor | Decision Tree (depth 5) + Random Forest (50 trees), final estimator KNN |
No hyperparameter tuning is done in either pipeline — the does not
tune, so neither does this run.
---
## 5. Results R²
The
the "Verified" column is what this project actually measured by running
the code (test set n=3,931, seed 42). **R² is not accuracy.** R² = 0.9782
means the model explains 97.82% of the variance of Yield in the test set;
it does not mean 97.82% of predictions are "correct".
### Pipeline B — with EDA (the notebook's final pipeline; full table: `outputs/tables/model_comparison_eda.csv`)
| Model | Verified test R² | Verified test adj. R² | Verified test RMSE | Verified test MAE |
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
### Pipeline A — without EDA (full table: `outputs/tables/model_comparison_noeda.csv`)
| Model | Verified test R² | Verified test RMSE | Verified test MAE |
|---|---|---|---|
| XGBoost | **0.9825** | 109.88 | 8.76 |
| Stacking Regressor | 0.9815 | 113.02 | 7.78 |
| Random Forest | 0.9806 | 115.90 | 8.45 |
| Gradient Boost | 0.9793 | 119.63 | 10.77 |
| CatBoost | 0.9791 | 120.18 | 10.00 |
| Decision Tree | 0.9776 | 124.43 | 7.85 |
| Bagging Regressor | 0.9635 | 158.83 | 16.98 |
| LGBM | 0.9469 | 191.51 | 14.73 |
| AdaBoost | 0.9237 | 229.59 | 21.38 |
| Ridge | 0.8187 | 353.96 | 61.65 |
| Lasso | 0.8186 | 354.05 | 57.30 |
| Voting Regressor | 0.4996 | 587.98 | 97.45 |
| ElasticNet | 0.2559 | 717.00 | 132.09 |
| Linear Regression | 0.0002 | 831.08 | 143.44 |
| KNN | −0.2080 | 913.55 | 148.27 |
**What this means:** the "97%" in the title is consistent with the
verified numbers — Gradient Boosting scores test R² 0.9793 without EDA
and 0.9782 with EDA — **as R², not as accuracy**. The best test R² in
either pipeline is XGBoost without EDA (0.9825). The EDA pipeline does not
beat the no-EDA pipeline on R²; its value is the VIF/skewness diagnosis,
not a better score. The dramatic pipeline-A failures are a scaling story,
not a modelling story: without the PowerTransformer, Linear Regression
scores R² 0.0002 and KNN scores **−0.2080** (worse than predicting the
mean), because the unscaled Fertilizer values (up to 4.8e9) wreck the
linear fit and the distance metric; after transformation the same models
score 0.8187 and 0.9736. Decision Tree memorises the training set in both
pipelines (train R² 1.0000).
**The honest baseline nobody should skip:** predicting each row's
per-crop mean (fitted on train, scored on test) already gives test
R² = **0.8147** — so 81.5 points of the 97.8 are just "which crop is it".
The models earn roughly 16 further points on top of that, and cut MAE
from 30.24 (per-crop mean) to 10.26 (Gradient Boosting). But MAE 10.26
against a median Yield of 1.03 means the typical absolute error is about
**ten times the typical yield** — the R² looks good only because Coconut
rows (mean 8,652) stretch the variance the R² is computed against.
**Best test R² (with-EDA pipeline):** Gradient Boosting, 0.9782 (RMSE 122.82, MAE 10.26).
**Best test R² (overall):** XGBoost without EDA, 0.9825 (RMSE 109.88, MAE 8.76).
**Best test MAE (with-EDA pipeline):** KNN, 9.22 (R² 0.9736).
**Best test MAE (overall):** Stacking Regressor without EDA, 7.78 (R² 0.9815).
---
## 6. Model validation
### 6.1 5-fold cross-validation (training set, n=15,721; with-EDA scaled features)
5-fold CV, scoring R². Full table: `outputs/tables/cv_table.csv`.
| Model | CV R² mean ± std | CV R² scores |
|---|---|---|
| CatBoost | 0.9749 ± 0.0070 | 0.9849, 0.9646, 0.9723, 0.9800, 0.9728 |
| Random Forest | 0.9710 ± 0.0099 | 0.9740, 0.9657, 0.9566, 0.9867, 0.9721 |
| Gradient Boost | 0.9687 ± 0.0094 | 0.9637, 0.9561, 0.9730, 0.9841, 0.9668 |
| KNN | 0.9500 ± 0.0234 | 0.9187, 0.9642, 0.9499, 0.9852, 0.9320 |
| XGBoost | 0.9473 ± 0.0505 | 0.9803, 0.8468, 0.9686, 0.9747, 0.9662 |
| Linear Regression | 0.8413 ± 0.0283 | 0.7884, 0.8423, 0.8729, 0.8486, 0.8542 |
**Reading:** CV agrees with the single test split — CatBoost, Random Forest
and Gradient Boosting sit at 0.97, Linear Regression at 0.84. XGBoost is
the least stable across folds (std 0.0505, one fold at 0.8468), which is
why its single-split test R² (0.9691 with EDA) should not be over-read.
### 6.2 Best-model diagnostics (Gradient Boosting, with-EDA pipeline, refit; test set n=3,931)
Full predictions: `outputs/tables/best_model_test_predictions.csv`.
Chart: `outputs/figures/actual_vs_predicted.png`,
`outputs/figures/residuals.png`.
| Metric | Value |
|---|---|
| Test R² (refit) | 0.9782 |
| Test RMSE (refit) | 122.72 (122.82 in the comparison table — same model, refit) |
| Test MAE (refit) | 10.26 |
| Residual mean | 3.85 |
| Residual std | 122.67 |
| Residual min / max | −2,241.23 / 3,606.30 |
Residuals are centred near zero but with a very long tail: the standard
deviation (122.67) is more than a hundred times the median Yield (1.03).
The actual-vs-predicted chart hugs the diagonal only because the Coconut
rows stretch both axes to ~21,000; for the bulk of rows (Yield ≈ 1) the
scatter around the line is wide relative to the values being predicted.
### 6.3 Feature importance (Gradient Boosting, with-EDA pipeline)
Full table: `outputs/tables/feature_importance.csv`.
Chart: `outputs/figures/feature_importance.png`.
| Feature | Importance |
|---|---|
| Crop_Coconut | **0.8559** |
| Pesticide | 0.0552 |
| Annual_Rainfall | 0.0429 |
| State_West Bengal | 0.0164 |
| State_Karnataka | 0.0156 |
| State_Telangana | 0.0118 |
| State_Goa | 0.0010 |
| State_Assam | 0.0009 |
| Crop_Sugarcane | 0.0001 |
| everything else | < 0.0001 each (most exactly 0.0) |
**Reading:** one dummy variable carries 86% of the model's importance.
The model is, to a first approximation, a Coconut detector plus small
adjustments for pesticide, rainfall and a few states. Every other crop
dummy has importance ≈ 0. This is the mechanism behind the high R² in
Section 5: separating 172 Coconut rows (mean Yield 8,652) from 19,480
other rows (mean Yield ≈ 4.41 without Coconut) explains most of the
variance by itself.
### 6.4 Train–test gap (with-EDA pipeline; full table: `outputs/tables/overfitting_gap.csv`)
| Model | Train R² | Test R² | R² gap |
|---|---|---|---|
| Gradient Boost | 0.9891 | 0.9782 | 1.09 |
| Stacking Regressor | 0.9832 | 0.9748 | 0.84 |
| KNN | 0.9729 | 0.9736 | −0.07 |
| CatBoost | 0.9987 | 0.9720 | 2.67 |
| XGBoost | 0.9995 | 0.9691 | 3.04 |
| Decision Tree | 1.0000 | 0.9618 | 3.82 |
| Random Forest | 0.9946 | 0.9548 | 3.98 |
| Bagging Regressor | 0.9902 | 0.9554 | 3.48 |
| Linear Regression | 0.8482 | 0.8187 | 2.95 |
The gaps are small in R² terms (0.8–4.0 points) — the trees overfit the
training set (Decision Tree train R² is exactly 1.0000) but still
generalise to the random test split, because the test rows are the same
crops, states and years as the training rows. A time-based split (train on
earlier years, test on later years) would be the stricter check, and the
notebook does not do one.
---
## 7. Graphs and tables
All files are generated by running the notebook. Figures are PNG (150 dpi);
tables are CSV.
### Figures — `outputs/figures/` (29 files)
| File | Content |
|---|---|
| `eda08_histograms.png` | Histograms of all numeric features |
| `eda09_boxplots.png` | Boxplots of all numeric features (IQR outliers) |
| `eda11_correlation_heatmap.png` | Correlation heatmap |
| `eda12_yield_distribution.png` | Yield distribution |
| `eda13_yield_by_season.png` | Yield distribution by Season |
| `eda14_yield_by_crop.png` | Mean Yield by Crop |
| `eda15_yield_vs_area.png` | Yield vs Area scatter |
| `eda16_yield_vs_production.png` | Yield vs Production scatter |
| `eda17_yield_vs_rainfall.png` | Yield vs Annual_Rainfall scatter |
| `eda18_yield_vs_fertilizer.png` | Yield vs Fertilizer scatter |
| `eda19_yield_vs_pesticide.png` | Yield vs Pesticide scatter |
| `eda20_yield_by_year.png` | Yield by Crop_Year |
| `eda21_crop_counts.png` | Crop value counts |
| `eda22_season_counts.png` | Season value counts |
| `eda23_state_counts.png` | State value counts |
| `eda24_yield_by_state.png` | Total Yield by State |
| `eda25_rainfall_by_state.png` | Total Annual_Rainfall by State |
| `eda26_production_by_state.png` | Total Production by State |
| `eda27_area_by_state.png` | Total Area by State |
| `eda28_inputs_by_year.png` | Fertilizer / Pesticide totals by year |
| `eda29_zero_yield.png` | Zero-yield rows by crop |
| `eda30_yield_correlation.png` | Ranked correlation of each numeric feature with Yield |
| `model_r2_noeda.png` | Train/test R² by model, without EDA |
| `model_rmse_noeda.png` | Train/test RMSE by model, without EDA |
| `model_r2_eda.png` | Train/test R² by model, with EDA |
| `model_rmse_eda.png` | Train/test RMSE by model, with EDA |
| `actual_vs_predicted.png` | Actual vs Predicted Yield (Gradient Boosting, test set n=3,931) |
| `residuals.png` | Residuals vs Predicted Yield (Gradient Boosting, test set n=3,931) |
| `feature_importance.png` | Top 15 feature importances (Gradient Boosting, with-EDA pipeline) |
### Tables — `outputs/tables/` (21 files)
| File | Content |
|---|---|
| `dataset_summary.csv` | Descriptive statistics (`describe()`) |
| `categorical_summary.csv` | Counts, unique values, top value per categorical column |
| `missing_counts.csv` | Literal NaNs and missing % per column (all 0) |
| `outliers_iqr.csv` | IQR outlier counts per numeric feature |
| `correlation_matrix.csv` | Full correlation matrix |
| `eda30_yield_corr.csv` | Ranked correlation of each numeric feature with Yield |
| `yield_by_crop.csv` | Mean Yield per crop |
| `yield_by_season.csv` | Count, mean, median, max Yield per season |
| `yield_by_year.csv` | Count, mean, median Yield per year |
| `yield_by_state.csv` | Total Yield per state |
| `inputs_by_year.csv` | Fertilizer / Pesticide totals per year |
| `zero_yield_crops.csv` | Crops with Yield == 0 rows |
| `skewness.csv` | Skewness of Annual_Rainfall, Fertilizer, Pesticide |
| `vif_before.csv` | VIF before dropping Fertilizer |
| `vif_after.csv` | VIF after dropping Fertilizer |
| `model_comparison_noeda.csv` | Train/test R², adjusted R², RMSE, MAE — 15 models, without EDA |
| `model_comparison_eda.csv` | Train/test R², adjusted R², RMSE, MAE — 15 models, with EDA |
| `cv_table.csv` | 5-fold CV R² (mean, std, scores) — 6 models |
| `best_model_test_predictions.csv` | Actual vs predicted Yield + residuals (Gradient Boosting, test set n=3,931) |
| `feature_importance.csv` | Gradient Boosting feature importances (all 90 features) |
| `overfitting_gap.csv` | Train–test R² and RMSE gaps per model (with-EDA pipeline) |
### Other files in this folder
| File | Content |
|---|---|
| `crop-yield-97.ipynb` | **The new notebook** — 86 code cells, 0 markdown cells, executed, no errors |
| `data/crop_yield.csv` | The dataset (19,689 rows as downloaded; 19,652 used) |
| `REPORT.md` | This report |
| `README.md` | Short README with how to run and the results table |
---
## 8. Limitations
stored outputs, so the "97%" exists only as the headline figure. The
verified Gradient Boosting test R² (0.9782 with EDA, 0.9793 without)
is consistent with that title **as R²**, but no number in the notebook
file itself confirms which model or split the title refers to.
2. **"97%" is R², not accuracy.** This is a regression task. R² = 0.9782
means 97.82% of Yield variance is explained, not that 97.82% of
predictions are right. Any summary that calls it "accuracy" is wrong.
3. **The R² is mostly crop identity.** Predicting the per-crop mean alone
gives test R² 0.8147. One dummy (`Crop_Coconut`) carries 85.6% of the
best model's feature importance, because Coconut yields average 8,652
against an overall median of 1.03. The model is largely separating one
crop measured in different units from the rest.
4. **Absolute errors are large for typical rows.** Best-model test MAE is
10.26 while median Yield is 1.03 — the typical error is about ten times
the typical yield. RMSE is 122.82 and residual std is 122.67, with
residuals ranging from −2,241 to +3,606. For a farmer asking "what will
my field yield?", an error of ±10 on a true value near 1 is not a good
prediction, whatever the R² says.
5. **Yield is almost Production / Area (r = 0.9965).** Both pipelines
correctly exclude Area and Production, but the target is therefore
close to a deterministic ratio of two excluded columns. A model that
was given those columns would look near-perfect without learning
anything about farming. Any future extension must keep them excluded
— or model the ratio explicitly and say so.
6. **Mixed units in the target.** Coconut (nuts) and the rest (mostly
tonnes/ha) are pooled into one Yield column. A cleaner analysis would
model crops separately or standardise units; as it stands, the pooled
R² is not comparable across crops.
7. **Random split, not a time split.** Train and test rows are the same
crops, states and years (1997–2019), so the test set measures
interpolation, not forecasting. Nothing here says the model would
predict a future year or an unseen state.
8. **No hyperparameter tuning, no external test set.** All models use
default settings (except where noted in Section 4); the Decision Tree
memorises the training set (train R² 1.0000). No separate district,
year or dataset was used to check the model.
9. **Zero-yield rows and outliers are kept as-is.** 112 rows have Yield
exactly 0 (failed crops or missing production) and ~15% of rows are IQR
outliers in every numeric column. The models were fit on them without
discussion of whether zeros are real failures.
10. **Not a farming advice tool.** This is a learning / portfolio notebook.
It must not be used to advise planting, input use or expected harvest.
---
## 9. How to run
```bash
# 1. Go to this folder
cd 22-crop-yield-97
# 2. Use the project Python environment (sklearn, pandas, matplotlib, seaborn, xgboost, lightgbm, catboost, nbconvert)
~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute \
crop-yield-97.ipynb \
--output crop-yield-97.ipynb \
--ExecutePreprocessor.timeout=900
```
The notebook reads `data/crop_yield.csv` if present; if the file is missing it
`data`.
Running it regenerates all files under `outputs/figures/` and
`outputs/tables/`. Runtime was 4m 29s; on this shared VM it took
about 86 minutes of wall time under heavy contention (load average 6–18
for much of the run) — allow at least an hour on a busy machine, and do
not run it in `/tmp` (512 MB tmpfs; the executed notebook alone is 3.5 MB
and the run writes 29 figures and 21 tables).
---
