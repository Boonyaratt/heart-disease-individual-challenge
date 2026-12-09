# Heart disease threshold selection

How many positive cases does the model recover when the decision threshold moves below 0.5?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## The precision–recall trade-off

At the selected threshold 0.10513, **OOF F2 was 0.54522**, positive-class precision was 0.24553 and recall was 0.78465 (cell 12). At 0.5, recall fell to 0.08363. Selection and reporting use the same OOF probabilities. F2 gives recall more weight than precision.

![Positive-class recall rises at lower thresholds as precision falls. The F2 curve emphasizes recall.](figures/oof-threshold.png)

Positive-class recall rises at lower thresholds as precision falls. The F2 curve emphasizes recall.

## How it works

I used the Individual Heart Disease Prediction challenge to model the recorded history of heart disease or attack. The labeled train.csv supports threshold selection, and the test and sample submission tables define the prediction rows.

AutoGluon trains and combines tabular models. Each out-of-fold probability comes from a model that held that row out. The notebook sweeps thresholds to trade precision for recall. A companion experiment trains a manual ensemble on the same individual challenge.

```mermaid
flowchart TD
    n0["Challenge records"]
    n1["Feature preparation"]
    n2["AutoGluon ensemble"]
    n3["OOF probabilities"]
    n4["F2 threshold search"]
    n5["Class prediction"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
```

## Challenge brief

The Individual challenge distributes train.csv, test.csv and sample_submission.csv. Kaggle uses F2 for the submitted predictions, which gives recall more weight than precision. The threshold reported below was selected on out-of-fold training predictions.

The submission requires a class decision for each test record. A missed positive lowers recall, which F2 emphasizes. The notebook therefore evaluates thresholds on held-out probabilities before converting test probabilities into labels.

- [Kaggle challenge brief](https://www.kaggle.com/competitions/super-ai-engineer-ss-6-individual-heart-disease-prediction) · [Kaggle data files](https://www.kaggle.com/competitions/super-ai-engineer-ss-6-individual-heart-disease-prediction/data)

## Run the project

Use the individual challenge train, test and submission tables. Run feature preparation and AutoGluon bagging before extracting OOF probabilities and sweeping thresholds. The manual ensemble is a separate run.

[Main notebook](notebooks/main.ipynb) · [Manual ensemble](notebooks/manual-ensemble.ipynb)

Archived source: `fixheart_disease_autogluon_best_quality_2h.ipynb`. Cell numbers refer to the saved notebook order.
