# Experiment reproducibility checklist

Use this checklist whenever you train or compare a model.

## Record the experiment
- [ ] Give the experiment a descriptive name.
- [ ] Record the dataset source and version or download date.
- [ ] Record the target, feature set, and rows excluded.
- [ ] Record the validation strategy and random seed.
- [ ] Record preprocessing and model hyperparameters.
- [ ] Record package versions when practical.

## Keep evaluation honest
- [ ] Fit transformations on training data only.
- [ ] Keep validation and test data separate from fitting.
- [ ] Do not repeatedly tune against the final test set.
- [ ] Compare models on identical splits or folds.
- [ ] Save the metric definition and the decision threshold.

## Make results inspectable
- [ ] Keep code cells or scripts in a clear execution order.
- [ ] Add short explanations for non-obvious feature transformations.
- [ ] Label generated tables and figures.
- [ ] Save predictions with the required identifier and target columns.
- [ ] Verify output row counts and missing values before submission.

A reproducible result is one another person can regenerate from documented inputs and steps, not merely a notebook that ran once on a particular machine.