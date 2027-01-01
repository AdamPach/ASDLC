# ADR

Applies when judging whether a decision needs an ADR, or when writing an ADR or the ADR map.

## When to Create

Offer an ADR only when all three hold; the developer decides:
- Hard to reverse: changing the decision later has a meaningful cost.
- Surprising without context: a future reader would ask why it was done this way.
- Result of a real trade-off: genuine alternatives existed, and one was chosen for specific reasons.

## Format

```markdown
# <The decision, stated as an active sentence>

Status: <Planned | Accepted | Superseded>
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

- `Planned`: decided; the code does not follow it yet. `Accepted`: in force. `Superseded`: replaced by another ADR.
- Developer accepts the ADR → create it `Planned`. Decision needs no implementation or is already implemented → create it `Accepted`.
- Planned → edit any part in place; move a replaced choice to `Rejected options` with the reason.
- Planned decision implemented → set `Accepted`.
- Accepted → only `Status` and `Superseded by` change. Decision changes → a new ADR states the full current decision and links the old one in `Supersedes`.
- ADR becomes or is created `Accepted` → set each ADR in its `Supersedes` to `Superseded` and fill `Superseded by`; until then the old ADR stays `Accepted`.
- ADR superseded → check each ADR whose `Depends on` links it; its decision no longer holds → change it too, per its status.

## ADR Map

```markdown
# Decisions

- [<ADR title>](adr/<file>.md) <(Planned), only while the ADR is Planned>: <Summary, copied from the ADR.>
  Read when: <The tasks that must follow this decision.>
```

- Create the map with the first ADR. Entries copy the ADR's title and `Summary`; `Read when` exists only in the map. Sort entries alphabetically by title.
- Update the map in the same change that creates an ADR or changes its title, `Status`, or `Summary`; ADR superseded → remove its entry. `Read when` may change whenever the tasks it names change.
