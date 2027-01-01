---
name: area-docs
metadata:
  version: "0.0.1"
description: "Write and maintain the project's area documents (docs/areas/) and their map (docs/AREAS.md): how one part of the project works now, holding only knowledge AI cannot get from the code, or can get only by reading many files. Use when a work item or the developer asks to document a part of the project, update an area document, or convert an existing document into one, or before editing these files."
---

# Goal

Give AI and developers the important knowledge about one part of the project that the code does not show, or shows only across many files, in the fewest plain words. Describe the code as written, not as planned.

# Inputs

- **Task:** Create, update, or convert. Missing → infer it from the request.
- **Source:** Create → the part of the project to document. Update → the code change. Convert → the existing document.

# Terminology

- **Area document:** `docs/areas/<area>.md`; describes how one part of the project works now. File name: lowercase, hyphenated.
- **Scope:** the code paths an area document covers, named in its `Scope` line.
- **Area map:** `docs/AREAS.md`; lists each area document with its `Read when` and `Scope`.
- **Content test:** a statement passes when both hold:
  - Hard to get: the code, including configuration, does not show it, or shows it only across many files.
  - Costly to miss: without it, a task in the `Scope` would likely make a wrong change or repeat a long analysis.

# Procedure

## 1. Read

1. Read the area map; then each area document whose `Scope` or `Read when` relates to the source.
2. Read the source. Create or convert → also read the code it covers.
3. Create or convert, and an area document already covers that part → write into it instead of creating a new one.

## 2. Check

1. Collect the statements to add, change, or remove. Update → only those the change affects, and any other statement you notice is wrong.
2. Check each statement:
   - Fails the content test or the Content rules in [AREA.md](AREA.md) → leave it out, or remove it from the document.
   - The code contradicts it → write what the code does. The developer stated it → ask which is right.
   - The code does not confirm it → write it only when the developer or a project document states it, or you observed it by running the project. Otherwise ask the developer or leave it out.

## 3. Write

1. Create or convert, and no statement passes → write nothing, leave the original unchanged, go to 4. Report.
2. Area document has no statement left → delete it and its map entry.
3. Write the other area documents and update the area map per [AREA.md](AREA.md).
4. Convert → remove the moved parts from the original and update links to them. Parts remain → show them with the reason each was left out; ask whether to keep or delete the original. Nothing remains → delete it.

## 4. Report

1. List the changed files, the facts left out because nothing confirms them, and knowledge that belongs in the glossary or an ADR. No document created → state why.
