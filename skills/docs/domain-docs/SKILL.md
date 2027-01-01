---
name: domain-docs
metadata:
  version: "0.1.0"
description: "Write and maintain the project's glossary (docs/GLOSSARY.md, docs/glossary/) and ADRs (docs/adr/), checking new terms and decisions against the recorded ones. Use when a skill or the developer asks to record or change a term or decision, or before editing these files or their maps. Can be limited to only the glossary or only ADRs."
---

# Goal

Keep the glossary and ADRs a consistent record of the project's domain language and the decisions behind it, holding only knowledge the code does not show. Write nothing that conflicts with a recorded term or decision until the developer resolves the conflict.

# Inputs

- **Source:** The knowledge to record: the chat, or the documents the request names.
- **Write scope:** Glossary, ADRs with the ADR map, or both. Missing → both. Limits only writing: read and check the other document, never change it.

# Terminology

- **Glossary:** `docs/GLOSSARY.md`; after a split also the context glossaries `docs/glossary/<context>.md` and the glossary map `docs/GLOSSARY-MAP.md`.
- **ADR:** one decision record, `docs/adr/YYYY-MM-DD-<short-name>.md`; the date is the creation date.
- **ADR map:** `docs/ADRS.md`; lists each Planned and Accepted ADR with its `Summary` and `Read when`.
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
   - Contradicts a Planned or Accepted ADR → ask whether to keep or change it. Skip an Accepted ADR that a Planned ADR links in `Supersedes`.
   - Decision → judge whether it qualifies for an ADR per `When to Create` in [ADR.md](ADR.md).
3. Ask one question per conflict. Write nothing a conflict affects until the developer resolves it.

## 3. Write

Write only within the write scope; leave the rest for the report.

1. Term resolved → write it per [GLOSSARY.md](GLOSSARY.md) at once; do not batch terms until the end.
2. Decision qualifies → offer an ADR per [ADR.md](ADR.md); developer accepts → write it and update the ADR map.
3. Conflict resolved against an ADR → change it per its status in [ADR.md](ADR.md).
4. Planned decision implemented → update its ADR per [ADR.md](ADR.md).

## 4. Report

1. List the changed files, unresolved conflicts, and the terms and qualifying decisions that belong outside the write scope.
