# Release Policy

## Versioning

Use semantic versioning:

- MAJOR: incompatible rule behavior change
- MINOR: new rules or major quality improvement
- PATCH: small fixes, wording corrections, metadata updates

## Release Checklist

- [ ] Upstream sync record completed
- [ ] Coverage map fully updated
- [ ] Chinese readability gate passed
- [ ] Regression gate passed
- [ ] Manual review files marked `passed`
- [ ] Release notes completed

## Required Release Notes Sections

- Covered changes from humanizer
- Covered changes from stop-slop
- Chinese localization adaptations
- Deferred or rejected items and reasons

## Rollback Rule

If severe quality regression is reported, rollback to previous tag and open hotfix within 48 hours.
