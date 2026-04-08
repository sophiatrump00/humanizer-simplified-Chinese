# Upstream Sync Workflow

## Purpose

Keep timely upstream updates from both sources while preserving localized design.

Sources:

- humanizer
- stop-slop

## Sync Triggers

- Weekly scheduled scan
- On-demand sync when upstream has a release or major rule change

## Sync Steps

1. Fetch upstream changes and record commit/release refs.
2. Update mirror snapshot metadata in `upstream/`.
3. Diff upstream rules against current normalized rule map.
4. Classify each change:
   - adopted
   - adapted
   - deferred (with issue)
   - rejected (with reason)
5. Update merge layer and zh localization layer.
6. Run quality gates:
   - upstream coverage gate
   - Chinese readability gate
   - regression gate
7. Prepare release notes and publish only if all gates pass.

## SLA Targets

- Critical upstream rule changes: merge within 72 hours
- Normal upstream updates: merge within 14 days

## Tracking Fields

Each sync batch must record:

- upstream source
- upstream ref/version
- sync date
- owner
- status
- coverage summary

## Blockers

Do not release if:

- unmapped upstream changes exist
- manual readability review is pending for required files
- regression gate fails
