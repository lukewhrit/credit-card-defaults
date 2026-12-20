# Credit Card Defaults

A Python and scikit-learn project that predicts whether a credit-card customer
will default on their next payment. The accompanying Jupyter notebook walks
through data cleaning, exploratory analysis, fairness checks, model training,
threshold tuning, and interpretation.

## Overview

The project uses the UCI "Default of credit card clients" dataset: 30,000
Taiwanese credit-card customers with demographic information, six months of
billing and payment history, and a binary default outcome.

The analysis asks whether the customer's most recent payment behavior and
account history can identify likely defaulters one month ahead. It also
examines whether the model can be improved by different features and
classification thresholds.

## Key findings

- **Recent payment status is the strongest warning sign.** Customers who were
  late in September 2005 defaulted at a 50.3% rate, compared with 13.8% for
  customers who were not late.
- **Lower credit limits, repeated late payments, and low payments relative to
  bills** are associated with higher default risk.
- **Random forest performed best**, with cross-validated AUC of 0.781 and test
  AUC of 0.772.
- Lowering the random forest threshold from 0.50 to 0.30 raised defaulter recall
  from 36.5% to 56.7%, at the cost of lower precision and more false alarms.
- `SEX` was excluded from the predictive model, although some other features
  may act as proxies for protected attributes.

These results are an early-warning model, not an automated credit decision.

## Models compared

The notebook compares:

- Majority-class baseline
- Logistic regression
- Linear discriminant analysis
- K-nearest neighbors
- Decision tree
- Random forest

The random forest used 300 trees with a minimum of five samples per leaf.
K-nearest neighbors and decision-tree depth were tuned using five-fold
cross-validation on the training data only.

## Project structure

```text
.
├── Group8_Credit_Defaults.ipynb    # Main analysis notebook
├── Group8_Credit_Default_Report.pdf
├── Group8_Project_Proposal.pdf
├── credit_defaults.xls              # UCI source dataset
├── LICENSE
└── README.md
```

## Getting started

### Prerequisites

- Python 3
- Jupyter Notebook or JupyterLab
- NumPy
- pandas
- matplotlib
- SciPy
- scikit-learn
- `xlrd` for reading the legacy `.xls` dataset

Install the Python dependencies:

```bash
python -m pip install jupyter numpy pandas matplotlib scipy scikit-learn xlrd
```

For a version of `xlrd` that can read legacy `.xls` files, use
`xlrd>=2.0.1`.

### Run the notebook

From the repository root:

```bash
jupyter notebook Group8_Credit_Defaults.ipynb
```

Run the cells in order. The notebook reads `credit_defaults.xls` and sets a
fixed random state so the split and model results are reproducible.

## Data

The source dataset is the UCI Machine Learning Repository's
[Default of credit card clients](https://doi.org/10.24432/C55S3H) dataset,
originally published by I-Cheng Yeh.

It contains:

- Credit limit
- Demographics: sex, education, marriage status, and age
- Six months of repayment status
- Six months of bill amounts
- Six months of previous payment amounts
- Whether the customer defaulted in the following month

The notebook renames `PAY_0` to `PAY_1`, folds undocumented education and
marriage codes into an `other` category, and adds features including average
bill amount, months late, maximum delay, payment ratio, and utilization.

## Evaluation

The data is split 80/20 with stratification to preserve the approximately 22%
default rate. Models are assessed with accuracy, recall, precision, F1, and
ROC AUC.

At the default 0.50 threshold, the random forest caught 36.5% of defaulters.
After tuning the threshold to 0.30 using cross-validated training predictions,
it caught 56.7% of defaulters with 52% precision.

The threshold choice is a tradeoff: a lower threshold finds more defaulters but
creates more false alarms. A production system should choose it based on the
actual costs of missed defaults and unnecessary interventions.

## Limitations

- The dataset represents one Taiwanese bank in 2005 and may not generalize to
  other countries, banks, or time periods.
- Only six months of history and one-month outcomes are available.
- Bill and payment columns are highly correlated, which can make individual
  logistic-regression coefficients unstable.
- Credit limit may reflect the bank's earlier risk assessment rather than a
  pure causal influence.
- Other features may act as proxies for demographic attributes even though sex
  was excluded.
- The notebook treats UCI source categories as analysis labels and does not
  provide a deployable credit-decision system.

## Authors

DS 2010 Final Project, Group 8:

- Nathan Hackett
- John McGrory
- Luke Whritenour

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
