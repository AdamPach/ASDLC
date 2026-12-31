# ASDLC

## How to Use ASDLC

- When working on a feature: read its documents in its folder under `docs/features/`, listed in the Document Map.
- When a feature's `FEATURE.md` has a Status line: the feature is not ready; its Open Questions are unresolved.
- When a work item's implementation is finished and automated tests pass: tick it in `PLAN.md`; remove its Stopped note.
- When a session stops before then: write one indented note under the work item in `PLAN.md`: `Stopped: <where>; <why>`, including blockers waiting on the user. Replace an existing note.

## Document Map

- `docs/features/` (not committed): one `<short-name>/` folder per feature, holding:
  - `FEATURE.md`: the feature's business description; the source of its requirements.
  - `references/`: files `FEATURE.md` links.
  - `PLAN.md`: the work item checklist, ticked when done, and the implementation decisions.
  - `work-items/`: one implementation instruction file per work item.

## Skill Map

- `domain-docs`: writes the project's glossary (`docs/GLOSSARY.md`) and ADRs (`docs/adr/`) and checks terms and decisions against them. Invoke it when a work item or the user asks to record or change a term, a decision, or an ADR's status.
