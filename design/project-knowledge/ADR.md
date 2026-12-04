# ADR.md Template

Applies to: every ADR in `docs/adr/`. Step 6 of `FUTURE-STEPS.md` moves this file next to the decision skill.

```markdown
# <The decision, stated as an active sentence>

Status: <Proposed | Accepted | Superseded>
Summary: <One sentence: what was decided and the problem it solves.>
Read when: <The tasks that must follow this decision.>
Scope: <Area names from docs/areas/, or code paths, this decision governs.>
Depends on: <Links to the ADRs this decision relies on.>
Supersedes: <Links to the ADRs this decision replaces.>
Superseded by: <Link to the ADR that replaces this one.>

## Context
<The problem and the forces that made a choice necessary: requirements, constraints, incidents, costs, team skills. Only forces the code does not show.>

## Decision
<What was chosen, in active voice. The rule that future work must follow.>

## Rejected options

### <Option>
<Why it was rejected.>

## Consequences
<Accepted downsides and limitations; follow-up work the decision requires.>

## Revisit when
<Conditions that would make this decision wrong: premises, thresholds, external changes.>
```

- Always: metadata lines are plain `Field: value` lines below the title; no YAML front matter.
- Always: the file name carries the creation date; the ADR has no date field.
- When `Depends on`, `Supersedes`, or `Superseded by` has no value: omit the line.
- Always: at least one rejected option. When no real alternative existed, the decision gets no ADR.
- Always: state only knowledge the code does not show. Link an area document instead of describing the implementation.
- When the decision requires implementation: the ADR is created with `Status: Proposed`; when its implementation is done, `Status: Accepted`.
- When the decision requires no implementation: the ADR is created with `Status: Accepted` once the developer confirms it.
- When an ADR is Proposed: any part may change.
- When an ADR is Accepted: only `Status` and `Superseded by` change.
- When an ADR is superseded: review every ADR whose `Depends on` links it.
- When a decision changes any part of an ADR: a new ADR states the full current decision and links the old one in `Supersedes`; the old ADR gets `Status: Superseded` and `Superseded by`.
