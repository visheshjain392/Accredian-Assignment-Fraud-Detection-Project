# Financial Transaction Fraud Analysis — Accredian Assignment

An exploratory data-analysis and machine-learning learning project from a prior assignment. The committed notebook contains transaction analysis, balance-related features and code for a random-forest prototype. It does not report a completed held-out evaluation or demonstrate a deployed real-time fraud detector.

## Dataset and setup

The CSV is not included in this repository. The existing dataset reference is [Download Dataset](https://drive.usercontent.google.com/download?id=1VNpyNkGxHdskfdTNRSjjyNa5qC9u0JyV&export=download&authuser=0). Its exact provenance and redistribution permission have not been independently verified; use only an authorized copy.

To run the notebook, place the authorized CSV at `data/fraud.csv` relative to the project directory, then open [`fraud_detection.ipynb`](fraud_detection.ipynb) in a compatible Jupyter environment. Libraries used or imported include Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn and imbalanced-learn.

## Exploratory work

- Inspect the saved data shape and target distribution.
- Explore transaction categories, amounts, missing values and balance-related relationships.
- Create origin and destination balance-difference features.
- Encode transaction types and define a random 80/20 record split.
- Include code for a random-forest classifier and feature-importance inspection.

These are exploratory steps, not validated fraud rules or causal findings. The committed notebook does not show a successfully executed random-forest fit, logistic-regression baseline or held-out metric results. SMOTE is imported but has not been applied.

## Why accuracy alone can mislead

The notebook's saved outputs show 6,362,620 rows, including 6,354,407 negatives and 8,213 positives. An illustrative rule that predicted every row as negative would therefore have approximately **99.87% accuracy but 0% positive recall**. This calculation is based on saved counts, not a trained-model score or an independent rerun of the data.

## Evaluation limitations and next steps

Before relying on a model, establish dataset provenance and the information available at the intended prediction time. The current random record split does not establish future-period performance; post-transaction balances may be unavailable at a pre-transaction decision point. Use an appropriate time-ordered or otherwise leakage-safe split, fit preprocessing only on training data, and compare against explicit baselines with precision, recall, average precision, confusion matrix and other appropriate metrics. Document the test set, threshold and dependencies.

See scikit-learn's [time-series validation guidance](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html) and [average precision documentation](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.average_precision_score.html).

No actual fraud prevention, reduced financial loss, client result, or production readiness is established by this assignment.

## Author

Vishesh Jain
