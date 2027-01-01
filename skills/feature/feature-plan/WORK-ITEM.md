# WORK-ITEM.md Template

```markdown
# NN: <Title>

Feature: [FEATURE.md](../FEATURE.md) · Plan: [PLAN.md](../PLAN.md)

## Goal
<What this work item achieves.>

## Covered behavior
<Feature behavior and business rules it implements. Enabler: what it prepares and for which work items.>

## Implementation details
<What to change and where. Cite the decisions it applies (D<n>); link their ADRs and the area documents the work needs.>

## Documentation updates
Once automated tests pass, before ticking this work item:
- <Document, linked when it exists>: <what to update and why>. <How, when a skill maintains it: run `<skill>`.>

## Not included
<Related behavior left for later work items, or None.>

## Acceptance criteria
<Manual verification steps and expected results. Last step: the project builds and starts, and existing automated tests pass.>
```

- State, type, and complexity live only in `PLAN.md`.
- Documentation updates: one line per document the split assigns to this work item; ADR → `domain-docs`, area document → `area-docs`; none → omit the section.
