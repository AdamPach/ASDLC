# ADR

Applies when writing an ADR in `docs/adr/` or the ADR map `docs/ADRS.md`.

## Files

- ADRs: `docs/adr/YYYY-MM-DD-<short-name>.md`; the date is the creation date.
- ADR map: `docs/ADRS.md`, created with the first ADR; lists every Proposed and Accepted ADR.

## When to Create

Offer an ADR only when all three hold; the developer decides:
- Hard to reverse: changing the decision later has a meaningful cost.
- Surprising without context: a future reader would ask why it was done this way.
- Result of a real trade-off: genuine alternatives existed, and one was chosen for specific reasons.

## Format

```markdown
# <The decision, stated as an active sentence>

Status: <Proposed | Accepted | Superseded>
Summary: <One sentence: what was decided and the problem it solves.>
Scope: <Area names from docs/areas/, or code paths, this decision governs.>
Depends on: <Links to the ADRs this decision relies on.>
Supersedes: <Links to the ADRs this decision replaces.>
Superseded by: <Link to the ADR that replaces this one.>

## Context
<The problem and the forces that made a choice necessary. Only forces the code does not show.>

## Decision
<What was chosen, in active voice. The rule that future work must follow.>

## Rejected options

### <Option>
<Why it was rejected.>

## Consequences
<Accepted downsides and limitations; follow-up work the decision requires.>

## Revisit when
<Conditions that would make this decision wrong.>
```

## Rules

- Metadata are plain `Field: value` lines; no YAML front matter, no date field. Omit `Depends on`, `Supersedes`, or `Superseded by` when empty.
- At least one rejected option; without a real alternative, the decision gets no ADR.
- Only knowledge the code does not show. Link an area document instead of describing the implementation; use glossary terms.

## Status

- Decision requires implementation → create it `Proposed`; set `Accepted` when the implementation is done.
- Decision requires no implementation → create it `Accepted` once the developer confirms it.
- Proposed → any part may change. Decision dropped before implementation → delete the ADR.
- Accepted → only `Status` and `Superseded by` change.
- Decision changes any part of an Accepted ADR → a new ADR states the full current decision and links the old one in `Supersedes`; the old one gets `Status: Superseded` and `Superseded by`.
- ADR superseded → check each ADR whose `Depends on` links it; its decision no longer holds → supersede it too.

## ADR Map

```markdown
# Decisions

- [<ADR title>](adr/<file>.md) (<Proposed | Accepted>): <Summary, copied from the ADR.>
  Read when: <The tasks that must follow this decision.>
```

- Entries copy the ADR's title, `Status`, and `Summary`; `Read when` exists only in the map. Sort entries alphabetically by title.
- Update the map in the same change that creates an ADR or changes its `Status` or `Summary`. `Read when` may change whenever the tasks it names change. ADR superseded or deleted → remove its entry.
