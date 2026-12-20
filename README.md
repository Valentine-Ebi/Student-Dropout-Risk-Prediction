# Student Dropout Risk Prediction

## Project Overview

Student Dropout Risk Prediction is a machine learning project using the UCI student dataset to predict dropout risk and compare how well enrolment data alone performs against enrolment data combined with first-semester results.

The comparison uses 4,424 student records and gives both models the same limited number of review slots. The goal is to see whether the scores could help advisers prioritise supportive check-ins, not to make decisions about students.

## Project question

If academic advisers can check in with only 10% of students, how many recorded dropouts can a model flag using enrolment information alone? How does that change when first-semester results are available?

The **enrolment-only model** is the main early-warning result. The first-semester comparison is exploratory: the dataset does not record when students withdrew, so it cannot establish whether these results would be available early enough to intervene.

## Results at a glance

The same logistic regression model was fitted separately for each feature set. Both versions were evaluated on the same **885 held-out students**, including **284 recorded dropouts**, and each was limited to **89 review slots**.

| Held-out metric | Enrolment only | Enrolment + semester one |
| --- | ---: | ---: |
| Average precision, across thresholds | 0.529 | 0.799 |
| ROC AUC | 0.703 | 0.874 |
| Recorded dropouts flagged | 57 | 84 |
| Precision at the review budget | 64.0% | 94.4% |
| Recall at the review budget | 20.1% | 29.6% |
| Alerts for students not recorded as dropouts | 32 | 5 |
| Recorded dropouts not flagged | 227 | 200 |

First-semester results put **27 more recorded dropouts** within the same review budget. Even with that additional information, the model missed **200 of 284** recorded dropouts at the chosen capacity. These scores can help prioritise voluntary check-ins; they are not a substitute for other support channels or an individual assessment.

## Dataset and outcome

The [UCI Predict Students' Dropout and Academic Success dataset](https://archive.ics.uci.edu/dataset/697/predict) contains 4,424 student records from a Portuguese higher-education institution. The uploaded CSV contains 36 predictors and one outcome: 1,421 **Dropout**, 794 **Enrolled**, and 2,209 **Graduate**.

The binary target distinguishes **recorded dropout** from **not recorded as dropped out**. The latter group includes both Enrolled and Graduate; it does not imply that enrolled students eventually graduated. A separate test-set sensitivity check excludes students whose recorded status is Enrolled.

## Methodology

1. **Data audit and exploration:** checked column types, ranges, missing values, and exact duplicates; explored outcomes and academic indicators using the development set.
2. **Feature timing and preprocessing:** kept enrolment and semester-one predictors separate, excluded semester-two information and fields with uncertain timing, encoded unordered categories, engineered a first-semester approval rate, and standardised numeric inputs for logistic regression. Preprocessing was fitted within each training fold.
3. **Model comparison:** compared class-weighted logistic regression, random forest, and histogram gradient boosting with a no-skill baseline using five-fold stratified cross-validation. Logistic regression had the highest mean enrolment-only average precision (0.566) and was kept fixed as the model family for the two-snapshot comparison.
4. **Held-out evaluation:** used a stratified 80/20 development/test split, selected the model without looking at the test scores, and compared ranking performance and review capacity on the held-out set. An aggregate subgroup error check is included in the notebook.

## Reproduce the analysis

The notebook was tested with **Python 3.12**. From the repository root, the Windows PowerShell setup is:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

The input is `Data/Raw/data.csv`. If the CSV is not included in the checkout, it can be downloaded from the UCI dataset page and placed at that exact path. In VS Code with Jupyter support, open the [analysis notebook](Notebook/Student_Dropout_Risk_Prediction.ipynb), select the `.venv` Python kernel, and run all cells. The notebook contains saved outputs and regenerates four aggregate CSVs in `reports/` when executed.

## Repository contents

| File | Contents |
| --- | --- |
| [Analysis notebook](Notebook/Student_Dropout_Risk_Prediction.ipynb) | Full workflow, charts, model comparisons and conclusions |
| [Dependencies](requirements.txt) | Python packages for reproducing the analysis |
| [Cross-validation results](reports/cross_validation.csv) | Development-set comparison of models |
| [Holdout results](reports/holdout_metrics.csv) | Held-out ranking and review-budget metrics |
| [Resolved-status sensitivity](reports/resolved_status_sensitivity.csv) | Separate comparison without Enrolled outcomes |
| [Subgroup audit](reports/subgroup_audit.csv) | Aggregate error metrics by reported gender code; gender was excluded from modelling |
| [Project guide](PROJECT_GUIDE.md) | Quick reference for the project files and workflow |

## Limitations and Responsible Use
- **Generalisability:** The dataset comes from a single institution, and the model was evaluated using an internal held-out test set rather than an independent or subsequent student cohort.
- **Causal interpretation:** The findings identify predictive relationships but do not establish that any feature causes student dropout or that interventions would prevent it.
- **Intervention timing:** The absence of withdrawal timestamps limits the ability to determine whether first-semester predictions could support timely intervention.
- **Fairness:** The subgroup analysis provides descriptive insights into performance disparities but does not establish that the model is fair across all student groups.
- **Operational readiness:** Real-world implementation would require prospective validation, clearly defined prediction timelines, probability calibration, and appropriate intervention procedures.
The model is intended to support academic advisers in identifying students who may benefit from additional support, rather than automate decisions affecting students' academic status or access to institutional services.

## Dataset credit

Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). *Predict Students' Dropout and Academic Success*. UCI Machine Learning Repository. [DOI: 10.24432/C5MC89](https://doi.org/10.24432/C5MC89). Dataset licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
