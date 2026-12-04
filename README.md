# Titanic — Machine Learning Learning Journey

A 50-day, hands-on learning journey using the [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic). The goal is to build a sound understanding of the data science workflow—from understanding a dataset to preparing features, training models, and evaluating predictions.

This repository is a learning workspace. The focus is on understanding **why** each step is performed, not simply producing a competition submission.

## Learning roadmap

| Stage | Focus | Status |
|---|---|---|
| Day 01 | Dataset access and initial data understanding | Notebook available |
| Day 02 | Exploratory Data Analysis (EDA) | Notebook available |
| Upcoming | Data quality, missing values, feature preparation, baseline models, evaluation, and iteration | In progress |

The roadmap will be updated as the work progresses.

## Day 02 — Exploratory Data Analysis

**Notebook:** [02-eda.ipynb](./Notebooks/02-eda.ipynb)

The current EDA notebook explores the training and test datasets before modelling. Work includes:

- Locating the Kaggle competition files and loading the CSV datasets.
- Checking the dimensions of the training and test sets.
- Previewing records with `head()`, `tail()`, and a reproducible random sample.
- Inspecting column names and data types with `columns` and `info()`.
- Reviewing numerical summaries with `describe()`.
- Beginning to understand the target and the structure of the available features.

### Dataset snapshot

| Dataset | Rows | Columns |
|---|---:|---:|
| Training data | 891 | 12 |
| Test data | 418 | 11 |

The training set includes the `Survived` target column; the competition test set does not. The test set is intended for final prediction, not for fitting a model.

### Initial data-quality observations

The training data contains missing values in at least these fields:

- `Age`: 714 non-null values (177 missing).
- `Cabin`: 204 non-null values (687 missing).
- `Embarked`: 889 non-null values (2 missing).

These are observations from the training data inspection, not decisions about how the missing values should be handled. Missingness should be examined before choosing an imputation or feature-removal strategy.

## Repository structure

```text
titanic-ml-learning/
├── README.md
├── Notebooks/
│   ├── 01_data_understanding.ipynb
│   └── 02-eda.ipynb
└── docs/
    └── day-02-eda-notes.md
```

## Working environment

The current notebook is configured to locate the Kaggle competition files in the Kaggle notebook environment. If running elsewhere, update the dataset path to match the local or mounted location.

## Learning principles

- Understand the dataset before selecting an algorithm.
- Keep training data and competition test data separate.
- Use reproducible sampling when inspecting records.
- Distinguish an observation from an assumption or modelling decision.
- Record what was learned and why each analysis step matters.

---

*Learning in public, one small and reproducible step at a time.*
