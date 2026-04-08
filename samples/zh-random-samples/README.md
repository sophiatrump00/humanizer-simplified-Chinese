---
manual_review_required: true
review_status: pending
reviewer: ""
review_date: ""
review_score: ""
---

# Chinese Readability Sampling

Use this folder for random-sample readability gate artifacts.

## Sampling Procedure

1. Collect changed rules in current release candidate.
2. Randomly sample at least 20 rewrite cases.
3. Keep style distribution balanced:
   - short/medium/long
   - formal/technical/conversational

## Manual Scoring Sheet

For each sample, score 1-10:

- directness
- rhythm
- trust
- authenticity
- density

Pass threshold:

- average total >= 40/50
- no single sample below 32/50

## Storage Convention

- `batch-YYYYMMDD.md`: sample list and outputs
- `score-YYYYMMDD.md`: reviewer scores and decision
