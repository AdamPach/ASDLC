# Project Knowledge Decisions

Applies to: steps 7–10 of `FUTURE-STEPS.md`. Holds settled decisions until the step named in an item is done; that step moves the item to its final place and removes it here.

- **Locations** (final place: steps 7, 10; glossary and ADR locations are in `skills/draft/domain-docs/`):
  - Area documents: `docs/areas/<area>.md`.
  - Names: lowercase, hyphenated.
- **Index** (final place: steps 7, 10): [INDEX.md](INDEX.md). AI finds project knowledge through maps it maintains: `docs/AREAS.md` lists every area document with its `Read when` and `Scope`; `docs/ADRS.md` and `docs/GLOSSARY-MAP.md` are defined in `domain-docs`. `ASDLC.md` gets one Document Map entry each for `docs/GLOSSARY.md`, `docs/AREAS.md`, and `docs/ADRS.md`.
- **Conversion** (final place: step 7): the area skill may convert an existing project document into an area document.
- **ADR status** (final place: steps 9, 10; the full rules are in `domain-docs`):
  - When a decision is made and requires implementation: its ADR is Planned; the code does not follow it yet. A Planned ADR may change in place.
  - When a Planned ADR's decision is implemented, or a decision requires no implementation: its ADR is Accepted. An Accepted ADR never changes except its status lines.
  - When an ADR that replaces an Accepted ADR becomes Accepted: the replaced ADR becomes Superseded.
  - When a plan implements a Planned ADR: the work item that completes the implementation holds the instruction to update the ADR's status.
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
