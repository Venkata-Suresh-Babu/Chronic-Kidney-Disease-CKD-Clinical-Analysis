# Chronic kidney disease classification and stage analysis

Logistic regression achieved **96.56% accuracy** on the notebook’s evaluation split. The stage breakdown shows where the overall score falls short. For stage 4, random forest identified 85% of cases, compared with 77% for logistic regression.

[Power BI report](CKD%20Data%20analysis.pbix) · [Model comparison](Disease%20prediction%20analysis.ipynb) · [Training records](Training_CKD_dataset.csv)

## How common are the labels in the training file?

Of 21,000 records, 5,256 (25.03%) carry a CKD label. Nearly half of those fall in stages 1–2. The report lets readers compare groups by age and family history before reviewing the classifier results.

Open the report in Power BI Desktop to filter by kidney health, hypertension, diabetes, smoking status or family history. The two static previews below recreate the report’s visuals using its original background and the [training data](Training_CKD_dataset.csv). The age table uses ten-year bands, with the last band ending at age 84.

### Does the share of CKD cases differ by family history?

The two groups were almost even. Among records with a family history of kidney disease, 24.86% had a CKD label. Among those without one, the figure was 25.19%. That small gap describes this dataset only.

![CKD labels by family history. Yes, 2,614 of 10,513. No, 2,642 of 10,487.](docs/family.jpg)

### How do the stage counts vary with age?

The 40–49 group had the most records overall (3,361), while the 70–79 group had the most CKD cases (868). The 80–84 group covers only five years, so its raw counts are harder to compare with the other age groups.

![Counts by age and kidney health. Across all ages, 15,744 records were labelled healthy, 2,491 mild, 1,489 moderate, 856 severe and 420 kidney failure.](docs/age.jpg)

## Model evaluation

The notebook checked 36 columns and found no missing values or duplicate rows. It split the training file into 14,700 rows for training and 6,300 for evaluation, using a random seed of 42. The separate [testing file](Testing_CKD_dataset.csv) was unused.

Before fitting the models, the notebook removed eGFR, serum creatinine and the albumin-to-creatinine ratio. It then dropped 10 more features using an absolute correlation threshold of 0.70, scaled the features and used SMOTE to balance the training classes.

| Model | Accuracy | Macro F1 |
| --- | ---: | ---: |
| Logistic regression | 96.56% | 0.88 |
| Random forest | 81.02% | 0.78 |

With three quarters of the records labelled healthy, overall accuracy can hide mistakes in smaller groups. Macro F1 gives each label equal weight. Recall measures the share of records each model correctly identified within a given group.

| Actual label | Evaluation records | Logistic regression recall | Random forest recall |
| --- | ---: | ---: | ---: |
| Healthy kidney | 4,759 | 98% | 78% |
| Mild CKD (stages 1–2) | 722 | 95% | 92% |
| Moderate CKD (stage 3) | 463 | 97% | 94% |
| Severe CKD (stage 4) | 225 | 77% | 85% |
| Kidney failure (stage 5) | 131 | 82% | 79% |

Random forest’s higher stage 4 recall came alongside lower precision for mild CKD. Only 39% of its mild CKD predictions were correct, compared with 88% for logistic regression.

**Evaluation caveat.** The saved notebook fits the scaler separately on the evaluation rows. For a cleaner comparison, fit it once on the training rows and use `sc.transform(X_test)` for evaluation. The figures above come from the saved run and do not establish clinical performance.

## Run the analysis

From the repository folder, install the dependencies and start Jupyter. The notebook uses `imbalanced-learn` for SMOTE, so the command includes it separately.

```bash
python -m pip install -r requirements.txt imbalanced-learn jupyterlab
python -m jupyter lab "Disease prediction analysis.ipynb"
```

Keep `Training_CKD_dataset.csv` beside the notebook and run the cells in order.
