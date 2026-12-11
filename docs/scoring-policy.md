# Priority scoring policy

Current heuristic contributions:
| Signal | Points |
|---|---:|
| Service disruption wording | +35 |
| Security-related wording | +30 |
| Billing/payment blocker wording | +20 |
| Urgency indicators | Up to +10 |
| Broad customer impact | +10 |

The score is capped at 100: low (0-24), normal (25-49), high (50-74), critical (75-100).
This is a transparent heuristic, not a trained model or probability. Tune with support
leadership before production use.
