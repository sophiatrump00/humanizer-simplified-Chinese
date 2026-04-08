# Layer 1: Upstream Mirror

This layer stores upstream sync metadata and immutable source snapshots.

## Principles

- Mirror content should stay close to upstream
- No localization edits here
- Every snapshot must be traceable to upstream refs

## Outputs

- source refs
- version stamps
- diff summaries

## Current Sources

- humanizer upstream
- stop-slop upstream
