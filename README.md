# Appliance Energy Prediction Using Deep Learning

Predicts household appliance energy use (Wh) **10 minutes ahead** from multivariate time-series data.

**Final model:** Random Forest (test RMSE 57.38 Wh, R² 0.573)

---

## 1. Project Overview

### Dataset
| Item | Detail |
|---|---|
| Source | [UCI Appliances Energy Prediction](https://doi.org/10.24432/C5VC8G) |
| Records | 19,735 |
| Interval | 10 minutes |
| Period | January to May 2016 |
| Target | `Appliances` (Wh) |

### Method
1. **Exploration:** data checks, trends, correlations and outliers
2. **Preprocessing:** log transformation and standardization
3. **Features:** time, lag, rolling and other features; 25 selected by Random Forest importance
4. **Split (by time):** 70% training, 10% validation, 20% test
5. **Models:** Naive, Ridge and Random Forest baselines; LSTM, GRU and CNN-LSTM
6. **Optimization:** random search, dropout comparison and early stopping

Scalers are fitted on training data only.

---

## 2. Setup

The notebooks are designed for **Google Colab**.

1. Download this repository and upload the folder to Google Drive (`MyDrive`).
2. Check that the dataset is at `data/raw/energy_data_set.csv`.
3. In each notebook, set the project path (replace `Appliance-Energy-Prediction` with your Google Drive folder name):
   ```python
   base = '/content/drive/MyDrive/Appliance-Energy-Prediction'
   ```
4. After mounting Drive, install the dependencies:
   ```python
   !pip install -r "{base}/requirements.txt"
   ```

---

## 3. How to Run

Run each notebook from top to bottom, in this order:

| Order | Notebook | Purpose |
|---|---|---|
| Optional | `00_setup.ipynb` | Create the folders for a new setup |
| 1 | `01_eda_preprocessing.ipynb` | Data checks, charts and outliers |
| 2 | `02_feature_engineering.ipynb` | Create and select features |
| 3 | `03_modeling.ipynb` | Train, tune and evaluate models |

Hyperparameter tuning takes about an hour. Results may differ slightly between runs.

---

## 4. Results (Test Set)

| Model | MAE | RMSE | R² | MAPE (%) |
|---|---|---|---|---|
| Naive | 26.05 | 65.19 | 0.449 | 21.86 |
| Ridge | 23.91 | 58.82 | 0.552 | 19.89 |
| **Random Forest** | 25.00 | **57.38** | **0.573** | 21.44 |
| LSTM | 23.96 | 58.51 | 0.556 | 19.28 |
| GRU | 23.64 | 59.06 | 0.548 | 18.64 |
| CNN-LSTM | 24.65 | 60.04 | 0.533 | 19.07 |
| CNN-LSTM (tuned) | 23.87 | 60.33 | 0.528 | 18.46 |

Random Forest was selected on **validation RMSE**. CNN-LSTM was the best deep learning model on validation data.

---

## 5. Project Structure

```
├── data/
│   ├── raw/          # original dataset
│   └── processed/    # features and selected feature list
├── notebooks/        # 00 to 03
├── models/           # saved models
├── reports/          # report, plots and test results
├── requirements.txt
└── README.md
```

## 6. Limitations
The data covers one house for less than five months, and sudden energy spikes are difficult to predict.

## 7. References
1. Candanedo, L. M., Feldheim, V., & Deramaix, D. (2017). Data driven prediction models of energy use of appliances in a low-energy house. *Energy and Buildings*, 140, 81–97. https://doi.org/10.1016/j.enbuild.2017.01.083
2. Candanedo, L. (2017). Appliances Energy Prediction [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5VC8G
