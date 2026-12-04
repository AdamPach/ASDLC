# Project Knowledge Decisions

Applies to: steps 6–10 of `FUTURE-STEPS.md`. Holds settled decisions until the step named in an item is done; that step moves the item to its final place and removes it here.

- **Locations** (final place: steps 6, 7, 10):
  - Glossary: `docs/GLOSSARY.md`; context glossaries: `docs/glossary/<context>.md`.
  - ADRs: `docs/adr/YYYY-MM-DD-<short-name>.md`; the date is the creation date.
  - Area documents: `docs/areas/<area>.md`.
  - Names: lowercase, hyphenated.
- **Index** (final place: steps 6, 7, 10): [INDEX.md](INDEX.md). AI finds project knowledge through two maps it maintains: `docs/AREAS.md` lists every area document with its `Read when` and `Scope`; `docs/ADRS.md` lists every Proposed and Accepted ADR with its `Status` and `Summary`. The glossary needs no map: the root glossary's `## Contexts` list links the context glossaries. `ASDLC.md` gets one Document Map entry each for `docs/GLOSSARY.md`, `docs/AREAS.md`, and `docs/ADRS.md`.
- **Conversion** (final place: step 7): the area skill may convert an existing project document into an area document.
- **ADR template draft** (final place: step 6): [ADR.md](ADR.md). Its metadata are plain `Field: value` lines below the title, without YAML front matter.
- **Glossary format draft** (final place: step 6): [GLOSSARY.md](GLOSSARY.md). The root glossary holds project-wide terms; a context glossary holds the terms of one part of the application; the root's `## Contexts` list states each context's `Scope`, and Scopes never overlap. A term has one meaning per file; it may mean different things only in different context glossaries. AI proposes a split, and the developer decides, only when a term needs a second meaning or a group of terms is confined to one part of the code with its own boundary.
- **ADR creation conditions** (final place: step 6): the decision skill offers to create an ADR only when all three are true; the developer decides whether it is created:
  - Hard to reverse: changing the decision later has a meaningful cost.
  - Surprising without context: a future reader would ask why it was done this way.
  - Result of a real trade-off: genuine alternatives existed, and one was chosen for specific reasons.
- **ADR status** (final place: steps 6, 10):
  - When an ADR whose decision requires implementation is created: Proposed. Any part of a Proposed ADR may change.
  - When implementation of a Proposed ADR is done: Accepted.
  - When an ADR whose decision requires no implementation is confirmed by the developer: created as Accepted.
  - When a new ADR replaces an Accepted ADR: Superseded.
- **ADR fields** (final place: step 6): `Summary` states what was decided; `Read when` states which tasks must follow the decision; AI uses it to confirm that an ADR selected from the ADR map applies to its task; `Depends on` links the ADRs whose supersession requires reviewing this one; `Revisit when` states the conditions that would make the decision wrong.
- **Supersession** (final place: step 6): the new ADR links the old one in `Supersedes`; the old ADR changes only its `Status` and `Superseded by` lines.
- **Area document definition** (final place: step 7):
  - Always: an area document describes how one part of the project works now. Its readers are AI and developers.
  - Always: its `Scope` names the code paths it covers. Scopes may overlap; each fact lives in exactly one area document, and the others link to it.
  - Always: it holds only knowledge that a task in its `Scope` needs and that AI cannot get from the repository, or can get only by reading many files across it.
  - Always: it describes the project: what it does, how it is built, run, and developed, and what it requires from outside the project.
  - Never: how something outside the project is set up or operated; reasons for decisions (ADRs); terms (glossary); knowledge of a single feature (feature documents); secret values; history.
  - When a pattern has many instances: state the pattern and how to find its instances; list the instances only when no search of the repository finds them.
- **Area document format draft** (final place: step 7): [AREA.md](AREA.md). Fixed metadata lines `Summary` (optional), `Read when`, and `Scope`; the body's sections fit the area and follow the writing rules, and every section passes the content test.
- **Area document creation** (final place: steps 7, 9, 10): AI offers to create an area document and the developer decides, or the developer asks for one.
  - When AI had to read many files across the repository to understand how a part of the project works: AI offers to create one.
  - When the developer explains in the chat how a part of the project works and the repository does not show it: AI offers to create one.
  - When a plan creates a new part of the project, or significantly changes a part no area document covers: the plan adds a work item that creates one.
  - When a task finds an existing project document that describes a part of the project: AI offers to convert it.
  - When the developer asks for a part of the project to be documented: AI creates one.
- **Area document update** (final place: steps 7, 9): when a work item changes files in an area document's `Scope`, the same work item updates the area document.
- **Partial changes** (final place: step 6): a decision that changes part of an ADR gets a new ADR that states the full current decision and supersedes the old one. There is no amend relation.
