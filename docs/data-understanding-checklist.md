# Data understanding checklist

Use this checklist before preprocessing or fitting a model.

## Dataset structure
- [ ] Record the number of rows and columns in each supplied split.
- [ ] Inspect column names and data types.
- [ ] Identify the target column and confirm its meaning.
- [ ] Check duplicate records and unexpected identifiers.
- [ ] Read the dataset's original feature descriptions.

## Data quality
- [ ] Count missing values by column and calculate missing percentages.
- [ ] Inspect numerical ranges and suspicious values.
- [ ] Review category frequencies, including rare categories.
- [ ] Check whether missingness differs across target classes.
- [ ] Distinguish genuine outliers from data-entry or encoding issues.

## Exploratory analysis
- [ ] Inspect target balance before choosing metrics.
- [ ] Compare survival rates across relevant groups.
- [ ] Include group sizes alongside rates to avoid over-interpreting tiny samples.
- [ ] Consider interactions, such as age with passenger class.
- [ ] Label plots clearly and state the denominator used.

## Leakage and split discipline
- [ ] Keep the held-out test set out of model selection.
- [ ] Split before learning imputers, scalers, encoders, or feature-selection rules.
- [ ] Use a pipeline or equivalent fit/transform discipline.
- [ ] Do not create features using information unavailable at prediction time.

Record observations and hypotheses separately. An exploratory pattern is not automatically a causal explanation.