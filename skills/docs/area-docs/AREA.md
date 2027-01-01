# Area Document

Applies when writing an area document or the area map.

## Format

```markdown
# <Area name>

Summary: <One sentence: what this part of the project does.>
Read when: <The tasks that need this document.>
Scope: <Code paths this document covers.>

## <Section that fits the area>
<Statements that pass the content test.>
```

- Metadata are plain `Field: value` lines; no YAML front matter. Omit `Summary` when the title already says it.
- No section is required. Order them from general to specific: what the part does, how it works, the rules for changing it, its exceptions.

## Content

- Covers what the part does, how it is built, run, and developed, and what it requires from outside the project.
- Leave out: how anything outside the project is set up or operated, knowledge of a single feature, secret values, history, and plans.
- Statement follows from a decision → link its ADR; do not restate the reasons.
- Statement names a domain concept → use the glossary term; do not define it.
- Scopes may overlap, but each fact lives in one area document; the others link to it.
- Pattern with many instances → state the pattern and how to find its instances. List the instances only when no search of the repository finds them.

## Style

- One fact per sentence, in plain words and the present tense. Use lists for rules and steps.
- No introductions, repetition, or background the code shows.
- Describe behavior and link its code by repository-relative path and symbol name; never copy code logic or use line numbers.

## Splitting

- Typical tasks in the `Scope` need only part of the document → propose splitting it into area documents with narrower Scopes; the developer decides.

## Area Map

```markdown
# Areas

- [<Area name>](areas/<area>.md): <Read when, copied from the area document.>
  Scope: <Scope, copied from the area document.>
```

- Create the map with the first area document; remove it with the last. It lists every area document, sorted alphabetically by name.
- Entries copy the document's lines and add nothing. Update an entry in the same change that creates, renames, or removes its document, or changes its `Read when` or `Scope`.
