# ASDLC

## How to Use ASDLC

### Before a Task: Read

The Document Map lists where each document is.

- Feature: its folder. A Status line in `FEATURE.md` means the feature is not ready; open questions remain.
- Domain concept: the glossary, including the context glossaries that cover the task.
- Code or a decision: the area documents and ADRs whose map entries match the task. The code does not follow a Planned ADR yet.

### After a Code Change: Update

Applies to every code change, with or without a work item, once automated tests pass and before reporting it done.

1. Area document is now wrong or incomplete: update it with `area-docs`.
2. Planned ADR is now fully implemented: set it to Accepted with `domain-docs`.
3. Work item is finished: tick it in `PLAN.md` and remove its Stopped note.

### When Ending a Task

- Work item is unfinished: write one indented note under it in `PLAN.md`, replacing an existing one: `Stopped: <where>; <why, including blockers>`.
- Part of the project has no area document, existing or planned: offer once to create it with `area-docs` when the task added or significantly changed that part, understanding it took many files, the user explained it and the repository does not show it, or another document describes it.

## Document Map

- `docs/features/` (not committed): one `<short-name>/` folder per feature, holding:
  - `FEATURE.md`: the feature's business description; the source of its requirements.
  - `references/`: files `FEATURE.md` links.
  - `PLAN.md`: the work item checklist, ticked when done, and the implementation decisions.
  - `work-items/`: one implementation instruction file per work item.
- `docs/GLOSSARY.md`: the project's domain terms. After a split, `docs/GLOSSARY-MAP.md` lists the context glossaries in `docs/glossary/`, the code each covers, and how they relate.
- `docs/AREAS.md`: the area documents in `docs/areas/`, each describing how one part of the project works now, with when to read it and the code paths it covers.
- `docs/ADRS.md`: the current decisions in `docs/adr/`, each with a one-sentence summary and the tasks that must follow it.

## Skill Map

- `area-docs`: creates and updates area documents and converts existing documents into them. Invoke it when a rule above, a work item, or the user calls for it.
- `domain-docs`: writes the glossary and ADRs and checks terms and decisions against them. Invoke it when a rule above, a work item, or the user asks to record or change a term, a decision, or an ADR's status.
