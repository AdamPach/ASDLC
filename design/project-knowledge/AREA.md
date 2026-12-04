# AREA.md Format

Applies to: every area document in `docs/areas/`. Step 7 of `FUTURE-STEPS.md` moves this file next to the area skill.

```markdown
# <Area name>

Summary: <One sentence: what this part of the project does.>
Read when: <The tasks that need this document.>
Scope: <Code paths this document covers.>

<Sections chosen for this area, following the rules below.>
```

## Rules

- Always: metadata lines are plain `Field: value` lines below the title; no YAML front matter.
- When `Summary` has no value: omit the line.
- Always: no section is required; the sections fit the area.
- Always: order content from general to specific: what the part does, how it works, the rules for changing it, its exceptions.
- Always: every section holds only knowledge that a task in the `Scope` needs and that AI cannot get from the repository, or can get only by reading many files across it. Remove a section no such task needs.
- Always: write prose a developer new to the project can follow; each section can be read alone.
- Always: link code by repository-relative file path and symbol name; never by line number.
- Never: copy code logic; describe its behavior and link its location.
- When a pattern has many instances: state the pattern and how to find its instances; list the instances only when no search of the repository finds them.
- When a statement follows from a decision: link the ADR; do not restate its reasons.
- When a statement names a domain concept: use the glossary term.
- When a fact belongs to another area document: link it; do not repeat it.
- Always: describe the current state in the present tense; no history.
- When typical tasks in the `Scope` need only part of the document: AI proposes splitting it into area documents with narrower Scopes; the developer decides.
