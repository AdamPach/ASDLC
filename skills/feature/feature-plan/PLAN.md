# PLAN.md Template

```markdown
# Plan: <Feature name>

Feature: [FEATURE.md](FEATURE.md)

## Work items

- [ ] [NN — <Title>](work-items/NN-<short-name>.md) · <Vertical slice | Enabler> · <Small | Medium | Large>

## Decisions

### D<n> — <Title of a decision with an ADR>
- Superseded by: D<n>
- ADR: [<ADR title>](../../adr/<file>.md)

### D<n> — <Title of a decision without an ADR>
- Superseded by: D<n>
- Decision: <chosen way>
- Why: <code facts, research facts, or the user's reasoning>
- Rejected: <option — reason | None>
```

- Work items: split order; new work items unticked.
- Replan → keep done work items ticked and unchanged, first in the list.
- Decisions: every implementation decision, in number order. One with an ADR links it and repeats none of its content.
- Replan edited a decision's Planned ADR in place → keep the entry and its number; update its title and link text.
- Superseded by: only on a decision a replan replaced in any other way; keep the decision otherwise unchanged. Give the replacing decision the next free number.
