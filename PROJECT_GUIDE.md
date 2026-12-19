# Student Dropout Risk Prediction

Can a model using enrolment data help prioritise supportive student check-ins, and how much does first-semester information improve the ranking? The retrospective comparison uses a fixed 10% review budget.

| File | Purpose |
| --- | --- |
| [Analysis notebook](Notebook/Student_Dropout_Risk_Prediction.ipynb) | Data audit, development-only EDA, feature timing, preprocessing, model comparison, holdout evaluation and recommendations |
| [Requirements](requirements.txt) | Tested core library versions and Jupyter kernel dependency |
| [Cross-validation results](reports/cross_validation.csv) | Five-fold development results for three classifiers and a prior baseline |
| [Holdout metrics](reports/holdout_metrics.csv) | Matching test cohort and review budget for both snapshots |
| [Resolved-status sensitivity](reports/resolved_status_sensitivity.csv) | Separate analysis excluding the unresolved Enrolled status |
| [Subgroup audit](reports/subgroup_audit.csv) | Aggregate errors by reported gender code, excluded from predictors |

## Reproducibility

The notebook expects the original UCI CSV at `Data/Raw/data.csv` and locates it from a relative project path. It uses a Python 3.12 Jupyter kernel with the dependencies in `requirements.txt`. The bundled notebook contains the executed outputs; a clean run regenerates four aggregate CSVs. The original CSV and individual predictions are not written by the notebook.

## Result in brief

The comparison used logistic regression, selected by development cross-validation. On the holdout, the enrolment model flagged 57 of 284 recorded dropouts in 89 review slots (average precision 0.529). With first-semester data it flagged 84 in the same 89 slots (average precision 0.799). The gain does not prove there was time for intervention: the archived data does not show when a student withdrew. The enrolment-only model remains the primary early-warning result.

## Source and licence

Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). [Predict Students' Dropout and Academic Success](https://doi.org/10.24432/C5MC89). UCI Machine Learning Repository. The source dataset is CC BY 4.0.
