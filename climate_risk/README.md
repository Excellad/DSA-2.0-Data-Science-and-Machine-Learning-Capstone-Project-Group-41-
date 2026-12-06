# Climate Risk and Health Prediction

This project predicts if a death record is climate sensitive, using age, gender, zone, location, date, temperature and rainfall. The data is from eastern Uganda (2007 to 2022).

## What we need to deliver
1. Jupyter notebooks showing the full machine learning steps
2. Visualizations of the main patterns
3. Model results and comparison
4. Summary of findings and recommendations
5. Explanation of what we did and why

## About the problem
- Type: classification (two classes)
- Target: `is_climate_sensitive` (1 = yes, 0 = no)
- Rows in train data: 3,146
- About 65% of records are 1 and 35% are 0
- Metrics: accuracy, precision, recall, F1 score, ROC-AUC
- The train data is split into training and validation sets. The test file is not used.

## Columns
| Column | Meaning |
|---|---|
| ID | Record ID |
| zone | Rural or Peri_urban |
| gender | Male or Female |
| deathdate | Date of death |
| age | Age at death |
| avg_temperature, max_temperature, min_temperature | Temperature at that place and date |
| precipitation | Rainfall at that place and date |
| latitude, longitude | Coordinates |
| location | Place of death |
| is_climate_sensitive | Target |
| location_name, district | Added during cleaning |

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

## Folders
```
climate/
├── README.md
├── data/
│   ├── raw/         original files (not changed)
│   └── processed/   cleaned data and final data for modeling
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_visualization.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_modeling.ipynb
│   └── 06_evaluation_optimization.ipynb
├── models/          saved final model
└── reports/         final report, scores and charts (figures/)
```

## How to run
Run the notebooks in number order. Each one uses the file made by the one before it.

| Notebook | Uses | Saves |
|---|---|---|
| 01_data_cleaning | data/raw/train.csv | data/processed/climate_clean.csv |
| 02_visualization and 03_eda | climate_clean.csv | charts |
| 04_feature_engineering | climate_clean.csv | data/processed/climate_features.csv |
| 05_modeling | climate_features.csv | reports/model_comparison.csv |
| 06_evaluation_optimization | climate_features.csv | models/final_model.joblib, reports/final_metrics.csv |

## Main results
The final model is a tuned Gradient Boosting classifier (accuracy 0.76, ROC-AUC 0.84 on the validation set). It finds about 89% of climate sensitive deaths, against about 74% for a simple age rule. Age and a labelling change around 2018 are the main drivers, and same-day weather adds nothing. It works in new places but not for later years. The full write-up is in `reports/final_report.md`.

Libraries needed: pandas, numpy, matplotlib, seaborn, scikit-learn, scipy, joblib, jupyterlab

