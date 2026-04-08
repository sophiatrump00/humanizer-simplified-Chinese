# Quality Gates

## 1) Upstream Coverage Gate

- Every upstream rule from humanizer and stop-slop must map to one of:
  - adopted
  - adapted
  - deferred (with reason)
  - rejected (with reason)
- No release is allowed when unmapped upstream changes exist.

## 2) Chinese Readability Gate (Manual)

This gate is mandatory for each release candidate.

### Sampling Rule

- Randomly sample at least 20 candidate rewrites from changed rules.
- Sampling should cover:
  - short text (<= 120 Chinese characters)
  - medium text (121-400 Chinese characters)
  - long text (> 400 Chinese characters)
  - formal/technical style
  - conversational style

### Human Scoring

Each sampled output is manually scored (1-10) on:

- directness
- rhythm
- trust
- authenticity
- density

Pass rule:

- average total score >= 40/50
- no sample below 32/50

If not passed, release is blocked.

### File-Level Manual Review Marking

Any file requiring human readability review must add frontmatter:

```yaml
manual_review_required: true
review_status: pending
reviewer: ""
review_date: ""
review_score: ""
```

And must be listed in `governance/manual-review-index.md`.

## 3) Regression Gate

- Run baseline sample set before and after upstream sync.
- If readability score drops by >= 3 points in any baseline case, block release.

## 4) Release Notes Gate

Release notes must include:

- upstream humanizer changes covered
- upstream stop-slop changes covered
- zh-localization adaptations
- deferred/rejected upstream items with rationale
