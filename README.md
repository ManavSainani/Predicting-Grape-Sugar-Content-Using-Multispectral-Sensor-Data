# Predicting Grape Ripeness from Light

**A comparison of regression models on multispectral sensor data**

DSC 201 Final Project — Manav Sainani and Justin Workman

## Overview

Growers use grape sugar content, measured in degrees Brix (°Brix), to decide when to harvest. Measuring it directly means picking grapes and testing the juice. This project asks how accurately multispectral sensor readings can estimate grape sugar, which regression model does it best, and whether PCA improves the estimates.

## Dataset

- Source: [Zenodo record 14177889](https://zenodo.org/records/14177889), file `Dataset_sensor.csv`
- 976 records and 14 columns originally. After removing 10 duplicate rows, 966 records remained.
- All samples are Tempranillo grapes, collected on 20 dates from 2024-07-29 to 2024-10-11.
- **Target:** `BRIX`, measured sugar content in °Brix.
- **Inputs (10):** F1–F8 (eight wavelength bands from 405 to 690 nm), `CLEAR` (white light) and `NIR` (near-infrared).
- Variety, date and the row ID were left out of the models so that predictions use sensor readings alone.

## Research questions

1. Which regression model has the lowest average test error, and how consistent is it across ten random splits?
2. Does PCA retaining 95% of the variance improve test performance?
3. How strongly is each sensor channel related to measured sugar?
4. Which five channels contribute most to the best model?

## Methods

- **Cleaning:** dropped the row ID and 10 duplicate records. No missing values. Seventeen readings above 39.42 °Brix (mean + 3 SD) and one reading of 0 were kept because nothing showed they were errors. The zero is excluded from MAPE only.
- **Models:** Linear Regression, Random Forest, XGBoost and Support Vector Regression (RBF kernel), each with and without PCA (95% variance), giving 8 configurations.
- **Preprocessing:** `StandardScaler`, plus optional `PCA(n_components=0.95)`, fitted inside each training fold.
- **Tuning:** `RandomizedSearchCV` with 5-fold cross-validation, scored by RMSE.
- **Replication:** 10 random 80/20 train/test splits (seeds 42–51). That gives 80 fitted models.
- **Metrics:** RMSE (main metric), MAPE, R² and MAE, each summarized as mean, standard deviation, minimum and maximum.
- **Feature importance:** permutation importance of the best model on the first split (seed 42).

## Results

Mean test scores over the 10 splits, ranked by RMSE:

| Model | Inputs | RMSE (°Brix) | MAPE (%) | R² | MAE (°Brix) |
|---|---|---|---|---|---|
| **SVR** | Original | **3.82** | 12.58 | 0.728 | 2.29 |
| Random Forest | Original | 3.94 | 12.71 | 0.710 | 2.39 |
| XGBoost | Original | 4.00 | 13.31 | 0.702 | 2.44 |
| Linear Regression | Original | 4.23 | 18.36 | 0.668 | 2.76 |
| SVR | PCA | 4.65 | 15.13 | 0.597 | 2.90 |
| Random Forest | PCA | 4.70 | 16.65 | 0.588 | 3.08 |
| XGBoost | PCA | 4.77 | 17.09 | 0.575 | 3.15 |
| Linear Regression | PCA | 4.79 | 19.78 | 0.574 | 3.36 |

Key findings:

- **SVR on the ten original channels was the most accurate**: RMSE 3.82 °Brix, MAE 2.29 °Brix, R² 0.728. XGBoost varied slightly less across splits (RMSE SD 0.37 vs. 0.43).
- **PCA made all four models worse.** On the first training split it reduced 10 channels to 3 components (95.7% of variance), but SVR test RMSE rose from 3.82 to 4.65 °Brix.
- **F8 (670–690 nm) mattered most.** It had the strongest correlation with sugar (−0.778). Shuffling it raised the best model's test RMSE by 5.01 °Brix. The next four channels were F5, F1, F2 and F6.
- Channels are strongly correlated (F5/F6 at 0.971, F7/F8 at 0.970), so importance rankings describe how the model uses the readings and do not show cause and effect.
- On the seed 42 split, four berries measured at 45 °Brix were predicted at only about 21–25 °Brix.

## Limitations, ethics and future work

- **Limitations:** one grape variety, one season and 20 sampling dates. Random splitting puts berries from the same date in both training and test sets, so results show performance on similar berries, not on a new season or vineyard.
- **Ethics:** large underestimates could delay a harvest, and with one variety the model may not suit other grapes or conditions. Predictions should be used alongside direct sugar measurements.
- **Future work:** test on a different season, add more varieties and compare errors by variety, and check the zero and very high °Brix readings against the original measurements.

## Repository contents

- `Manav___Justin_Predicting_Grape_Ripeness.ipynb` — the full analysis notebook (Google Colab)
- `Predicting_Grape_Ripeness_Presentation.pptx` — presentation slides
- `Presentation_Script.pdf` — timed speaking script

## How to run

1. Open the notebook in Google Colab (or Jupyter with Python 3).
2. Required packages: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `xgboost`, `requests`.
3. Run all cells in order. The notebook downloads the data directly from Zenodo, so internet access is needed. Running all 80 model fits takes a few minutes.

## Authors

Manav Sainani and Justin Workman
