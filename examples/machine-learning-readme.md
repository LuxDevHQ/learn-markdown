# Support Ticket Classifier

A sample ML README for routing synthetic support tickets to a team.

## Intended Use

The model suggests one of `billing`, `technical`, or `account` for staff review. It must not close tickets automatically or process secrets copied into ticket text.

## Training and Evaluation

```bash
python src/train.py --config configs/baseline.yaml
python src/evaluate.py --split test
```

| Metric | Value | Context |
| --- | ---: | --- |
| Macro F1 | 0.79 | Held-out synthetic test set |
| Accuracy | 0.83 | Class imbalance makes this incomplete alone |

## Prediction Example

```python
from classifier import predict_team

print(predict_team("I cannot reset my password"))
```

```text
account
```

## Risks and Monitoring

- Human reviewers must be able to override predictions.
- Track class-level recall and routing delays.
- Do not log raw sensitive ticket content.
- Re-evaluate when products or vocabulary change.

## Model Status

- [x] Synthetic baseline evaluated
- [ ] Production data review
- [ ] Security and fairness review
- [ ] Deployment approval

## Limitation

Sample metrics are instructional and do not support deployment. Production use requires representative data, error analysis, ownership, rollback, and monitoring.
