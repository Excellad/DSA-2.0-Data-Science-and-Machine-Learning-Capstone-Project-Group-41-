# Climate Risk and Health Prediction

Predicting whether a death record is **climate-sensitive** from age, gender, zone, location, date, temperature and rainfall (eastern Uganda, 2007 to 2022).

## Project deliverables (from the project brief)
1. Documented Jupyter notebooks covering the full workflow
2. Visualisations of key patterns
3. Model evaluation and comparison with appropriate metrics
4. Summary of findings, conclusions and recommendations
5. Clear explanation of approach, decisions and results

## Problem
| | |
|---|---|
| Task | Binary classification |
| Target | `is_climate_sensitive` (1 = climate-sensitive, 0 = not) |
| Rows | 3,146 (train) |
| Class balance | about 65% positive, 35% negative |
| Metrics | F1, ROC-AUC, precision, recall |
| Validation | Stratified split of the training data. The test file is not used. |

## Repository structure
```
climate/
├── README.md
├── data/
│   ├── raw/         # original files, never edited
│   └── processed/   # cleaned and engineered data
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_visualization.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_modeling.ipynb
│   └── 06_evaluation_optimization.ipynb
└── reports/         # final summary, figures
```

## How to run
Run the notebooks in numeric order. Each notebook reads the output of the one before it:

| Notebook | Reads | Writes |
|---|---|---|
| 01_data_cleaning | `data/raw/train.csv` | `data/processed/climate_clean.csv` |
| 02_visualization, 03_eda | `climate_clean.csv` | figures |
| 04_feature_engineering | `climate_clean.csv` | `data/processed/climate_features.csv` |
| 05_modeling | `climate_features.csv` | trained models |
| 06_evaluation_optimization | `climate_features.csv` | final metrics and tuned model |

Install: `pip install pandas numpy matplotlib seaborn scikit-learn jupyterlab`

## Data dictionary
| Column | Description |
|---|---|
| ID | Unique record identifier |
| zone | Rural or Peri_urban |
| gender | Male or Female |
| deathdate | Date of death |
| age | Age at death |
| avg_temperature, max_temperature, min_temperature | Temperature at the location and time of record |
| precipitation | Total precipitation at the location and time of record |
| latitude, longitude | Coordinates |
| location | Place name |
| is_climate_sensitive | Target |
| location_name, district | Added during cleaning |