# Classification model evaluation

The Titanic task is commonly framed as binary classification. No single metric tells the whole story, so choose metrics that match the question being asked.

## Useful metrics

| Metric | What it answers | Caution |
|---|---|---|
| Accuracy | What fraction of predictions were correct? | Can hide poor performance on a minority class |
| Precision | Of predicted survivors, how many were survivors? | Depends on the decision threshold |
| Recall | Of actual survivors, how many were identified? | May increase at the cost of precision |
| F1-score | What is the harmonic mean of precision and recall? | Does not directly measure probability quality |
| ROC-AUC | How well are positive cases ranked above negative cases? | Does not select a useful operating threshold |
| Confusion matrix | Which kinds of errors occurred? | Depends on the selected threshold |

## A sound comparison process

1. Choose a validation strategy before comparing models.
2. Use the same folds or holdout split for every candidate.
3. Fit preprocessing inside each training fold to avoid leakage.
4. Report the metric and validation design alongside each score.
5. Inspect the confusion matrix and class-specific precision/recall.
6. If probabilities matter, inspect calibration rather than relying on ranking metrics alone.
7. Select a threshold using validation data, not the final test labels.

## Communicating results

State whether a score comes from a single split, cross-validation, or a public leaderboard. Small differences may reflect split variation rather than a meaningful improvement. Include limitations and avoid claiming that feature importance demonstrates causation.