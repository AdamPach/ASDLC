---
name: domain-docs
metadata:
  version: "0.0.1"
description: "Write and maintain the project's glossary and ADRs. Use when a task names, adds, or changes a domain concept, makes a decision that is hard to reverse, or edits docs/GLOSSARY.md, docs/GLOSSARY-MAP.md, docs/glossary/, docs/adr/, or docs/ADRS.md. Checks new terms and decisions against the existing ones before writing."
---

# Goal

Keep the glossary and ADRs a consistent record of the project's domain language and the decisions behind it, holding only knowledge the code does not show. Write nothing that conflicts with a recorded term or decision until the developer resolves the conflict.

# Terminology

- **Glossary:** `docs/GLOSSARY.md`; after a split also the context glossaries `docs/glossary/<context>.md` and the glossary map `docs/GLOSSARY-MAP.md`.
- **ADR:** one decision record, `docs/adr/YYYY-MM-DD-<short-name>.md`; the date is the creation date.
- **ADR map:** `docs/ADRS.md`; lists each Proposed and Accepted ADR with its `Summary` and `Read when`.
- **Source:** the knowledge to record: the chat, or the documents the request names.
- **Candidate:** a term or decision in the source that is not recorded or differs from the record.

File and context names: lowercase, hyphenated.

# Procedure

## 1. Read

1. Read `docs/GLOSSARY.md`. `docs/GLOSSARY-MAP.md` exists → read it and each context glossary whose `Scope` covers the source.
2. Read `docs/ADRS.md`; then each ADR whose `Summary` or `Read when` relates to the source.

## 2. Check

1. Collect the candidates from the source.
2. Check each candidate against the glossary, the ADRs, and the code:
   - Conflicts with a glossary term: uses a word listed in `Avoid`, or a term in another meaning → name the conflict; ask which term or meaning applies.
   - Fuzzy, vague, or overloaded word for a domain concept → propose a precise canonical term.
   - Unclear relationship between concepts → test it with a concrete scenario, including edge cases; ask the developer to confirm the outcome.
   - Claim about how the project works → verify it in the code; contradiction → state it; ask which is right.
   - Contradicts an Accepted ADR → ask whether to keep or supersede it.
   - Contradicts a Proposed ADR → ask whether to change it.
3. Ask one question per conflict. Write nothing a conflict affects until the developer resolves it.

## 3. Write

1. Term resolved → write it per [GLOSSARY.md](GLOSSARY.md) at once; do not batch terms until the end.
2. Decision → offer an ADR per [ADR.md](ADR.md); developer accepts → write it and update the ADR map.
3. Conflict resolved against an ADR → change a Proposed ADR or supersede an Accepted one per [ADR.md](ADR.md).

## 4. Report

1. List the changed files and any conflicts left unresolved.
