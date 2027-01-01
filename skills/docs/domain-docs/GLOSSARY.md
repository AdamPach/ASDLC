# Glossary

Applies when writing a glossary file or `docs/GLOSSARY-MAP.md`.

## Files

- Not split: `docs/GLOSSARY.md` only, created when the first term is written.
- Split: `docs/GLOSSARY.md` holds the project-wide terms; each `docs/glossary/<context>.md` holds the terms of one part of the application; `docs/GLOSSARY-MAP.md` lists them all; it is created with the first context glossary and removed with the last.

## Format

```markdown
# <Glossary | <Context> Glossary>

## <Term>
<One or two sentences: what the term is.>
Avoid: <Synonyms not to use for this term.>
Code: <Code identifiers that name this term differently.>
```

## Rules

- One term per concept. List the other words for it in `Avoid`, including a renamed term's old name.
- A definition states what the term is, not what it does or how it is built. Bold other glossary terms.
- Only concepts specific to the project's domain; no general programming concepts, rules, history, or implementation.
- Omit `Avoid` or `Code` when empty. Sort entries alphabetically.
- Write terms the developer stated or confirmed; ask before adding or changing a term you inferred.
- Remove an entry when its concept leaves the domain.

## Splitting

- A term needs a second meaning in another part of the application, or a group of terms is used only inside one code boundary (a monorepo package or application, a separately deployed service) → propose a split; the developer decides.
- A context's `Scope` names code paths that no other context's `Scope` covers.
- A context never redefines a project-wide term. A term with different meanings in two contexts is defined in each, not in `docs/GLOSSARY.md`; a meaning that cannot get its own `Scope` → rename one of the terms instead.
- A context term used outside its `Scope` with the same meaning → move it to `docs/GLOSSARY.md`. A context whose `Scope` no longer exists → remove it.
- Two contexts exchange a concept → list the relationship in the map; omit `## Relationships` when none exist.
- Update the map in the same change that adds, renames, or removes a context, changes its `Scope`, or changes a relationship.

```markdown
# Glossary Map

## Glossaries

- [Project](GLOSSARY.md): Terms used across the whole project.
- [<Context>](glossary/<context>.md): <The part of the application this context covers, in one sentence.>
  Scope: <Code paths where the context's terms apply.>

## Relationships

- <Context> → <Context>: <What passes from the first to the second, and the term that names it in each.>
```
