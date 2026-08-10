# Customer Churn Exploration

A sample Data Science README for an interpretable churn experiment using synthetic customer data.

## Objective

Estimate which customers may churn next month so a retention team can prioritize review. Predictions support—not replace—human decisions.

## Dataset

Features include tenure, plan type, support contacts, and monthly charges. The target is `churned`. The sample contains no real customer data.

## Method

1. Split data into train and test sets before preprocessing.
2. Fit logistic regression as a baseline.
3. Compare a random forest using the same split.
4. Report precision, recall, and ROC AUC alongside class balance.

| Model | ROC AUC | Recall |
| --- | ---: | ---: |
| Logistic regression | 0.78 | 0.63 |
| Random forest | 0.82 | 0.68 |

## Run

```bash
pip install -r requirements.txt
python src/train.py
```

## Interpretation and Limitations

The random forest performs better on this held-out synthetic sample, but these numbers do not demonstrate production performance. Drift, subgroup performance, intervention costs, and false-positive harms require evaluation before use.

## Next Steps

- [ ] Add cross-validation and confidence intervals
- [ ] Evaluate performance across relevant subgroups
- [ ] Create a model card and monitoring plan
