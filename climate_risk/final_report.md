# Climate Risk and Health Prediction: Final Report

## 1. The problem
The goal is to predict if a death record is **climate sensitive** (1) or not (0). This is a classification problem. If a health team can tell which deaths are linked to climate, they can plan better for hot or rainy periods.

## 2. The data
- 3,146 death records from eastern Uganda (Iganga, Mayuge, Bugweri, Mbale and others), from 2007 to 2022
- Columns: age, gender, zone, location, date of death, temperature (average, max, min), rainfall, latitude and longitude
- About 65% of the records are climate sensitive and 35% are not
- The train file was split 80/20 into a training set (2,516 rows) and a validation set (630 rows). The test file was not used.
- The data appears to come from the Iganga-Mayuge surveillance site, where causes of death were assigned from verbal autopsy interviews. I could not find how the label `is_climate_sensitive` was defined.

## 3. What I did
| Step | What I did | Notebook |
|---|---|---|
| Cleaning | Checked missing values, duplicates and outliers. Fixed the date. Cleaned the long location text into a place name and a district. | 01 |
| Visualization | Drew charts of each column, the deaths over the years and the locations | 02 |
| EDA | Checked how each column relates to the target, split the target by time and age group, checked for interactions, ran simple tests | 03 |
| Feature engineering | Made date features, age groups, weather features and time period features. Changed categories to numbers. | 04 |
| Modeling | Trained 5 models, compared them with two baselines and cross-validation, and tested which feature groups help | 05 |
| Evaluation | Tuned Gradient Boosting (the model chosen in notebook 05), compared it with the age rule, studied its mistakes and important features, and tested it on new places and later years | 06 |
| Saving | Trained the final model again on all records and saved it with a small info file | 06 |

Main decisions:
- I kept the outliers because they are real weather values and real ages.
- I did the scaling inside a pipeline, after the split, so no information leaks from validation into training.
- I used ROC-AUC and F1 as the main scores because the classes are not equal, and I compared every model with two simple baselines.
- I chose Gradient Boosting from the model comparison (best recall, F1 and ROC-AUC on the validation set), then tuned it with cross-validation on the training set only, so the validation set was not used for tuning.
- I added time period features after the EDA showed that the target changed around 2018. These are made only from the date and the age.

## 4. Results
Models before tuning (validation set):

| Model | Accuracy | F1 | ROC-AUC |
|---|---|---|---|
| Always guess 1 | 0.651 | 0.788 | 0.500 |
| Simple age rule (age 4 or below) | 0.738 | 0.786 | 0.738 |
| Logistic Regression | 0.756 | 0.818 | 0.834 |
| Gradient Boosting | 0.756 | 0.823 | 0.838 |
| Decision Tree | 0.744 | 0.814 | 0.825 |
| Random Forest | 0.729 | 0.796 | 0.812 |
| KNN | 0.714 | 0.789 | 0.764 |

**Final model: tuned Gradient Boosting.** Among the five models it had the best recall, F1 and ROC-AUC on the validation set, and it tied for the best accuracy. Logistic Regression was almost as good and simpler, so the choice is close. My priority was to find as many climate sensitive deaths as possible. Because I chose the model by looking at validation scores, this model's validation scores are slightly optimistic.

| Final model vs baselines (validation set) | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Always guess 1 | 0.651 | 0.651 | 1.000 | 0.788 | 0.500 |
| Age rule (age 4 or below) | 0.738 | 0.839 | 0.739 | 0.786 | 0.738 |
| Final model | 0.757 | 0.772 | 0.890 | 0.827 | 0.840 |

- The model finds 365 of the 410 climate sensitive deaths (89%), against about 74% for the age rule.
- It wrongly says "climate sensitive" for 108 of the 220 deaths that were not (49%), and its precision (77%) is lower than the age rule's (84%).
- Accuracy is only about 2 points above the age rule. The model's advantage is finding more cases, at the cost of more false alarms.
- Training, cross-validation and validation ROC-AUC are 0.853, 0.818 and 0.840, so there is no serious overfitting.
- All scores in this report belong to the model trained on 80% of the records. After testing, I trained the same model again on all 3,146 records and saved it as the final model. That refitted model has seen every record, so its own score cannot be measured. The two models give the same class for about 95% of the validation records.

Which features help (logistic regression, validation ROC-AUC):

| Features used | ROC-AUC |
|---|---|
| All 35 features | 0.834 |
| Age features only | 0.787 |
| Weather features only | 0.520 |
| Everything except weather | 0.831 |
| Everything except year and time period features | 0.786 |
| Age + year + gender (11 features) | 0.834 |

Robustness checks (final model):

| Test | Accuracy | ROC-AUC | Combined score (0.6 F1 + 0.4 AUC) |
|---|---|---|---|
| Random 5-fold (what I used) | 0.743 | 0.820 | 0.815 |
| New places (grouped by location) | 0.751 | 0.823 | 0.819 |
| Train on 2007-2017, test on 2018-2022 | 0.620 | 0.598 | 0.670 |
| Age rule on 2018-2022 | 0.607 | 0.594 | 0.650 |
| Always guess 1 on 2018-2022 | 0.530 | 0.500 | 0.616 |

## 5. Key findings
1. **Age matters most.** 92% of children aged 1 to 4 and 79% of babies under 1 are climate sensitive, against about 30% of people aged 65 and above. Shuffling age drops the model's ROC-AUC by about 0.30.
2. **The target changed its behaviour around 2018.** For babies under 1, about 97% were climate sensitive before 2018 (620 records) and about 56% from 2018 on (492 records). The year effect in the model is mostly this change. The data does not say why it happened.
3. **Same-day weather adds nothing here.** A model with only weather features scores about 0.52 (0.5 is a random guess), and removing weather does not change the score. The weather is also the same for every record on a date, even in different villages, and every date has its own weather values. Research on this area reports weather effects that appear weeks after the weather, so this data cannot show such an effect even if it exists.
4. **There is no sign of a weather effect inside age groups.** Statistical tests compared the weather of the two classes inside three age bands (12 tests), and none was below 0.05. This does not prove that weather has no effect, because the weather in this data is the weather on the day of death.
5. **The model beats the simple rule only a little on accuracy,** but it finds more of the real cases (89% against 74%).
6. **The model is weak for adults aged 15 to 49** (about 56% correct). It is strongest for children aged 1 to 4 (about 95% correct).
7. **The model works in new places but not for later years.** Grouped by location the scores stay the same, but when it is trained on 2007 to 2017 and tested on 2018 to 2022 the ROC-AUC falls to about 0.60.
8. **Tuning and model choice matter little.** Four of the five models scored a validation ROC-AUC of 0.81 to 0.84 (KNN was lower), and tuning moved Gradient Boosting only from 0.838 to 0.840, so the limit is in the data.

## 6. Conclusions
The model can separate climate sensitive from non-climate-sensitive deaths better than a guess, and it finds more cases than a simple age rule. But it mostly does this using age and a change in labelling around 2018, not temperature and rainfall. With the weather data we have (one value per date for the whole area), I could not show a weather effect on the target, and I cannot say that weather has no effect. The model should not be used to predict years after 2022, because the labelling pattern may change again.

## 7. Recommendations
1. Use the model only as a screening tool. It is most useful for children under 5 and people aged 65 and above.
2. Find out why the labels changed around 2018, especially for babies, and retrain the model if the labelling rules changed.
3. Add better climate data, such as rainfall and temperature for the 7, 14 and 30 days before the death, and flood or drought indicators. Weather effects usually build up over time.
4. Add more details about each person and death, such as cause of death, health conditions and occupation. This is what the model needs for adults.
5. Set the cut-off according to what the health team needs. At 0.5 the model balances precision and recall. At 0.4 it finds about 95% of the climate sensitive deaths but gives more false alarms.
6. Collect more data for the small groups (ages 5 to 14 and 50 to 64) and for districts other than Iganga.

## 8. Limitations
- Only about 3,100 records, and about 74% are from Iganga
- Weather is one value per date for the whole area
- The meaning of the target changed around 2018 and the cause is unknown
- Scores come from one validation split of 630 records and can change a little with another split
- The saved model was refitted on all records, so only the 80% model has measured scores
- The test file was not used

## 9. Background reading
- Kiragga et al. (2025). Climate-driven malaria mortality among children in malaria-endemic areas of Uganda. BMC Public Health. doi:10.1186/s12889-025-23678-0
- Kiragga et al. (2024). Exploring Climate and Health Pathways in the INSPIRE Network. Harvard Dataverse. doi:10.7910/DVN/DHDNIC
- Kajungu et al. (2020). Cohort Profile: The Iganga-Mayuge Health and Demographic Surveillance Site, Uganda. International Journal of Epidemiology, 49(4).

## 10. Project files
- Notebooks: `notebooks/01_data_cleaning.ipynb` to `06_evaluation_optimization.ipynb`
- Charts: `reports/figures/`
- Model scores: `reports/model_comparison.csv` and `reports/final_metrics.csv`
- Saved models: `models/final_model.joblib` (refitted on all records), `models/model_train80.joblib` (the model the scores come from) and `models/model_info.json`
