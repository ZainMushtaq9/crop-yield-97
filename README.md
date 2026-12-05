# Crop Yield Prediction from Indian Agricultural Records

Predict crop yield (production per unit area) for Indian agriculture from 19,689 records covering 55 crops, 6 seasons and 30 states over 1997–2020 — with the target leak removed and the coconut problem stated plainly.

## Results

| Model | Test R² | Test RMSE | Test MAE | CV R² (3-fold) |
|---|---|---|---|---|
| Random Forest | 0.9787 | 130.6219 | 9.8939 | 0.9508 |
| XGBoost | 0.9274 | 241.1563 | 15.6619 | 0.9621 |
| LightGBM | 0.8935 | 292.0574 | 20.4267 | 0.8773 |
| Ridge | 0.8103 | 389.8232 | 64.6502 | 0.8449 |

- Test set: **3,938 held-out rows**; test mean Yield 79.22, best-model RMSE 130.62 — the error is set by the high-yield tail, not by ordinary crops.
- The headline R² is driven by one crop: the coconut indicator carries **84.61%** of the Random Forest importance, and coconut's mean absolute error is **1,013.72** while every other crop is under 6.07.
- `Production` was dropped before modelling: Yield is derived from Production and Area, so keeping it would leak the target (correlation 0.5708).
- Final live demo in the notebook: **0/3** under the strict 10%-relative-error rule (mean absolute error 0.86 over the three samples).

## Data

Indian agricultural records, 1997–2020, in `crop_yield.csv` (19,689 rows): Crop (55 values), Crop_Year, Season (6), State (30), Area, Annual_Rainfall, Fertilizer, Pesticide and Yield. The file is not shipped in the repository — place it beside the notebook before running. Missing values 0, exact duplicates 0. Yield median is 1.03 while coconut averages 8,652, which is why the per-crop error table in `REPORT.md` matters more than the headline R².

![Mean Yield by crop](figures/mean-yield-by-crop.png)

![Correlation heatmap, numeric columns](figures/correlation-heatmap.png)

![Predicted vs actual Yield, Random Forest](figures/predicted-vs-actual.png)

![Random Forest feature importance, top 15](figures/feature-importance.png)

![Residual distribution, Random Forest](figures/residual-distribution.png)

![Learning curve, Random Forest](figures/learning-curve.png)

## Files

- `22-crop-yield-97-github.ipynb` — the full analysis, 34 code cells, executed with stored outputs (0 errors).
- `REPORT.md` — the complete report: gap, innovation, methodology, dataset, results, validation, prediction demo, future plan, references, and rerun notes.
- `figures/` — the notebook's plot outputs: area-vs-yield.png, correlation-heatmap.png, feature-importance.png, fertilizer-vs-yield.png, learning-curve.png, mean-yield-by-crop.png, mean-yield-by-state-top15.png, mean-yield-trend-by-year.png, numeric-distributions.png, predicted-vs-actual.png, rainfall-vs-yield.png, residual-distribution.png, residuals-vs-predicted.png, yield-by-season.png.

## Rerunning

Python 3.12 with NumPy, pandas, Matplotlib, Seaborn, scikit-learn, XGBoost and LightGBM. Place `crop_yield.csv` in the same folder as the notebook and run it top to bottom — it regenerates `results_summary.csv`. All random seeds are fixed (`random_state=42`), so a rerun gives the same numbers.
