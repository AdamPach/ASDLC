# Index Format

Applies to: `docs/AREAS.md` and `docs/ADRS.md`. Step 7 of `FUTURE-STEPS.md` moves the area map format next to the area skill; step 6 moves the ADR map format next to the decision skill; step 10 moves the `ASDLC.md` entries into `ASDLC.md`.

## Area Map: `docs/AREAS.md`

```markdown
# Areas

- [<Area name>](areas/<area>.md): <Read when, copied from the area document.>
  Scope: <Scope, copied from the area document.>
```

- When the first area document is created: create `docs/AREAS.md`. Before that, no area map exists.
- When an area document is created, renamed, or removed, or its `Read when` or `Scope` changes: update its entry in the same change.

## ADR Map: `docs/ADRS.md`

```markdown
# Decisions

- [<ADR title>](adr/<file>.md) (<Proposed | Accepted>): <Summary, copied from the ADR.>
```

- When the first ADR is created: create `docs/ADRS.md`. Before that, no ADR map exists.
- When an ADR is created, or its `Status` or `Summary` changes: update its entry in the same change.
- When an ADR is superseded: remove its entry; the superseding ADR has its own entry.

## Rules for Both Maps

- Always: the document is the source; its map entry copies its lines and adds nothing.
- Always: entries are sorted alphabetically by link text.
- Always: a map lists every document of its type in its folder, except superseded ADRs.

## `ASDLC.md` Entries

Draft; step 10 sets the final text within the 100-line limit.

How to Use ASDLC:

- When a task names, adds, or changes a domain concept: read `docs/GLOSSARY.md` and the context glossaries whose `Scope` covers the task.
- When a task reads or changes code: read the area documents whose `Read when` or `Scope` in `docs/AREAS.md` matches the task.
- When a task makes a decision or changes code: read the ADRs whose `Summary` in `docs/ADRS.md` relates to the task.

Document Map:

- `docs/GLOSSARY.md`: the project's domain terms; its Contexts list links the context glossaries in `docs/glossary/` and states the code each covers.
- `docs/AREAS.md`: the area documents in `docs/areas/`, each describing how one part of the project works now, with when to read it and the code paths it covers.
- `docs/ADRS.md`: the current decisions in `docs/adr/`, each with a one-sentence summary.
