# WORK-ITEM.md Template

```markdown
# NN: <Title>

Feature: [FEATURE.md](../FEATURE.md) · Plan: [PLAN.md](../PLAN.md)

## Goal
<What this work item achieves.>

## Covered behavior
<Feature behavior and business rules it implements. Enabler: what it prepares and for which work items.>

## Implementation details
<What to change and where. Cite the decisions it applies (D<n>); link their ADRs.>

## Documentation updates
- Once automated tests pass, before ticking this work item: run `domain-docs` to set [<ADR title>](../../../adr/<file>.md) to Accepted.

## Not included
<Related behavior left for later work items, or None.>

## Acceptance criteria
<Manual verification steps and expected results. Last step: the project builds and starts, and existing automated tests pass.>
```

- State, type, and complexity live only in `PLAN.md`.
- Documentation updates: one line per ADR whose implementation this work item completes; none → omit the section.
