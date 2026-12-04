# Index Format

Applies to: `docs/AREAS.md` and the `ASDLC.md` entries for project knowledge. Step 7 of `FUTURE-STEPS.md` moves the area map format next to the area skill; step 10 moves the `ASDLC.md` entries into `ASDLC.md`. The ADR map and glossary map formats live in `skills/draft/domain-docs/`.

## Area Map: `docs/AREAS.md`

```markdown
# Areas

- [<Area name>](areas/<area>.md): <Read when, copied from the area document.>
  Scope: <Scope, copied from the area document.>
```

- When the first area document is created: create `docs/AREAS.md`. Before that, no area map exists.
- When an area document is created, renamed, or removed, or its `Read when` or `Scope` changes: update its entry in the same change.

- Always: the area document is the source; its map entry copies its lines and adds nothing.
- Always: entries are sorted alphabetically by link text.
- Always: the map lists every area document in `docs/areas/`.

## `ASDLC.md` Entries

Draft; step 10 sets the final text within the 100-line limit.

How to Use ASDLC:

- When a task names, adds, or changes a domain concept: read `docs/GLOSSARY.md`; when `docs/GLOSSARY-MAP.md` exists, also the context glossaries whose `Scope` covers the task.
- When a task reads or changes code: read the area documents whose `Read when` or `Scope` in `docs/AREAS.md` matches the task.
- When a task makes a decision or changes code: read the ADRs whose `Summary` or `Read when` in `docs/ADRS.md` relates to the task.

Document Map:

- `docs/GLOSSARY.md`: the project's domain terms. After a split, `docs/GLOSSARY-MAP.md` lists the context glossaries in `docs/glossary/`, the code each covers, and how they relate.
- `docs/AREAS.md`: the area documents in `docs/areas/`, each describing how one part of the project works now, with when to read it and the code paths it covers.
- `docs/ADRS.md`: the current decisions in `docs/adr/`, each with a one-sentence summary and the tasks that must follow it.
