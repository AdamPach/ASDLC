# GLOSSARY.md Format

Applies to: `docs/GLOSSARY.md` and every context glossary in `docs/glossary/`. Step 6 of `FUTURE-STEPS.md` moves this file next to the decision skill.

## Root Glossary: `docs/GLOSSARY.md`

```markdown
# Glossary

## Contexts

- [<Context>](glossary/<context>.md): <The part of the application this context covers, in one sentence.>
  Scope: <Code paths, or area names from docs/areas/, where the context's terms apply.>

## Terms

### <Term>
<One or two sentences: what the term is.>
Avoid: <Synonyms not to use for this term.>
Code: <Code identifiers that name this term differently.>
```

## Context Glossary: `docs/glossary/<context>.md`

```markdown
# <Context> Glossary

## Terms

### <Term>
<One or two sentences: what the term is.>
Avoid: <Synonyms not to use for this term.>
Code: <Code identifiers that name this term differently.>
```

## Rules

- When the first term is agreed: create `docs/GLOSSARY.md`. Before that, no glossary file exists.
- Always: an entry describes a concept specific to the project's domain. General programming concepts get no entry.
- Always: a definition has one or two sentences and states what the term is, not what it does or how it is built.
- Always: a glossary holds only terms. Rules, history, and implementation belong in ADRs and area documents.
- When a definition mentions another glossary term: write that term in bold.
- When the domain has several words for one concept: the entry uses one, and lists the others in `Avoid`.
- When `Avoid` or `Code` has no value: omit the line.
- Always: entries are sorted alphabetically under `## Terms`.
- When a concept leaves the domain: remove its entry.
- When a term needs a second meaning in another part of the application: AI proposes a split; the developer decides.
- When a group of terms is used only inside one part of the code that has its own boundary (a package or application in a monorepo, or a separately deployed service): AI proposes a split; the developer decides.
- When the developer accepts a split: move the terms into a context glossary and add the context to `## Contexts`.
- Always: a context's `Scope` is stated only in its `## Contexts` entry in the root glossary, and names code paths or areas that no other context's `Scope` covers.
- When a context term comes into use outside its `Scope` with the same meaning: move it to the root glossary.
- When a context's `Scope` no longer exists: remove the context glossary and its `## Contexts` entry.
- When no context glossary exists: omit `## Contexts`.
- Always: the root glossary holds the terms used across the whole project.
- Always: a term has at most one entry per file.
- When two parts of the application use one term with different meanings: each context glossary defines it, and the root glossary does not.
- When one of those meanings cannot be given a `Scope` that no other context covers: rename one of the terms instead of splitting.
- Always: a context glossary does not redefine a term from the root glossary.
- When a task changes the domain language: read the root glossary and every context glossary whose `Scope` in `## Contexts` covers the task.
