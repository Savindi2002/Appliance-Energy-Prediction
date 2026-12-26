# Appliance Energy Prediction Using Deep Learning

Predicts household appliance energy use (Wh) **10 minutes ahead** from multivariate time-series data.

## Dataset
Appliances Energy Prediction (UCI Machine Learning Repository): https://doi.org/10.24432/C5VC8G

19,735 records at 10-minute intervals, January to May 2016. Place the CSV at `data/raw/energy_data_set.csv`.

## Project Structure
```
├── data/
│   ├── raw/          # original dataset
│   └── processed/    # features and selected feature list
├── notebooks/
│   ├── 00_setup.ipynb
│   ├── 01_eda_preprocessing.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_modeling.ipynb
├── models/           # saved models
├── reports/          # report, plots and test results
├── requirements.txt
└── README.md
```

## How to Run (Google Colab)
1. Copy the project folder to Google Drive.
2. Open the notebooks in Colab.
3. In each notebook, set `base` to your project folder path, for example `/content/drive/MyDrive/Appliance-Energy-Prediction`.
4. Install the dependencies, using your project path:
   `!pip install -r /content/drive/MyDrive/Appliance-Energy-Prediction/requirements.txt`
5. Run `01`, `02` and `03` in order. `00_setup` is only needed to create the folders.

Hyperparameter tuning in `03_modeling` takes about an hour.

## Method
- Time-ordered split: 70% training, 10% validation, 20% test
- Log transformation and standardization, with scalers fitted on training data only
- 25 features selected by Random Forest importance
- Baselines: Naive, Ridge, Random Forest
- Deep learning: LSTM, GRU, CNN-LSTM

## Test Results
| Model | MAE | RMSE | R² | MAPE (%) |
|---|---|---|---|---|
| Naive | 26.05 | 65.19 | 0.449 | 21.86 |
| Ridge | 23.91 | 58.82 | 0.552 | 19.89 |
| Random Forest | 25.00 | 57.38 | 0.573 | 21.44 |
| LSTM | 23.96 | 58.51 | 0.556 | 19.28 |
| GRU | 23.64 | 59.06 | 0.548 | 18.64 |
| CNN-LSTM | 24.65 | 60.04 | 0.533 | 19.07 |
| CNN-LSTM (tuned) | 23.87 | 60.33 | 0.528 | 18.46 |

**Final model:** Random Forest, selected on validation RMSE. CNN-LSTM was the best deep learning model on validation data.

## Limitations
The data covers one house for less than five months, and sudden energy spikes are difficult to predict.
