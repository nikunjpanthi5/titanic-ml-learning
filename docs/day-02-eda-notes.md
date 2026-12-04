# Day 02 — Exploratory Data Analysis (EDA)

**Project:** Kaggle Titanic  
**Notebook:** [02-eda.ipynb](../Notebooks/02-eda.ipynb)  
**Goal:** Understand the structure and quality of the data before making preprocessing or modelling decisions.

## 1. What is EDA?

Exploratory Data Analysis is the process of inspecting and summarising a dataset to understand its structure, distributions, relationships, and potential quality issues.

EDA helps answer questions such as:

- How many observations and features are available?
- Which columns are numerical and which are categorical?
- Are values missing?
- What do numerical summaries tell us?
- Which questions should be investigated before modelling?

EDA is not just plotting graphs. Basic inspection, summaries, and asking useful questions are also part of it.

## 2. Load and locate the competition data

The notebook locates the Kaggle Titanic competition files and loads `train.csv` and `test.csv`.

The current notebook run found the files in:

```text
/kaggle/input/competitions/titanic
```

This is a Kaggle Notebook path. When using Colab or a local Jupyter environment, the dataset must be uploaded or mounted and the path adjusted.

## 3. Check dataset dimensions

The inspected datasets have these dimensions:

| Dataset | Rows | Columns |
|---|---:|---:|
| Training set | 891 | 12 |
| Test set | 418 | 11 |

The training set has one additional column because it contains `Survived`, the target variable. The competition test set does not include the target.

**Why check shape?** It confirms that the expected files loaded and gives an immediate overview of the amount of data available.

## 4. Preview records

The notebook uses:

- `head()` to inspect the first records.
- `tail()` to inspect the final records.
- `sample(..., random_state=42)` to inspect a reproducible random selection.

**Why use all three?** The beginning and end of a file may not represent the whole dataset. A random sample gives another view of records and can reveal values that are not obvious from the first few rows. A sample is still only a small subset, not a substitute for systematic checks.

## 5. Inspect columns and data types

The training data contains these 12 columns:

| Column | Description |
|---|---|
| `PassengerId` | Passenger identifier |
| `Survived` | Target: 0 = did not survive, 1 = survived |
| `Pclass` | Passenger class |
| `Name` | Passenger name |
| `Sex` | Sex recorded in the dataset |
| `Age` | Age |
| `SibSp` | Number of siblings/spouses aboard |
| `Parch` | Number of parents/children aboard |
| `Ticket` | Ticket identifier |
| `Fare` | Passenger fare |
| `Cabin` | Cabin information |
| `Embarked` | Port of embarkation |

The notebook uses `columns` to list feature names and `info()` to inspect non-null counts and data types.

**Why inspect data types?** Data types affect which summaries and transformations are appropriate. For example, a numerical identifier is not automatically a meaningful continuous measurement.

## 6. Review numerical summaries

The notebook uses `describe().T` to review count, mean, standard deviation, minimum, quartiles, and maximum for numerical columns.

A few observations from the current training data:

- The mean age is approximately 29.7 years, based on 714 available age values.
- The median age is 28 years.
- The mean fare is approximately 32.20.
- The target mean is approximately 0.38, representing the proportion of training records labelled as survived.

**Why use descriptive statistics?** They provide a quick numerical overview and can help identify unusual ranges, skewed variables, and missing observations. They do not explain the full distribution or prove relationships between variables.

## 7. Initial missing-value observations

The `info()` output shows:

| Column | Non-null | Missing |
|---|---:|---:|
| `Age` | 714 | 177 |
| `Cabin` | 204 | 687 |
| `Embarked` | 889 | 2 |

The counts above are for the 891-row training dataset.

**Interpretation:** Missingness is not equally distributed across columns. `Cabin` has many unavailable entries, while only two `Embarked` values are missing. This is an observation—not yet a decision to drop, fill, or otherwise transform any column.

## 8. What to investigate next

Before modelling, useful follow-up questions include:

1. How are survival labels distributed?
2. Does survival differ across passenger class or sex?
3. How are age and fare distributed, and are there extreme values?
4. Are missing values associated with other observed variables?
5. Could family-related columns be explored together?

These are questions for further analysis, not conclusions established by the initial inspection.

## Day 02 takeaway

A reliable modelling workflow begins with understanding what the data contains. Dataset dimensions, sample records, data types, descriptive statistics, and missing-value counts provide the foundation for later preprocessing and feature engineering.

*The notebook is the executable record; these notes explain the purpose and interpretation of the inspection steps.*
