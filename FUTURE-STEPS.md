# Future Steps

Applies to: planning ASDLC work not yet started. Items are listed in the order they are to be done; each item states what it requires. Remove an item when it is done.

## Project Knowledge Documents

Applies to steps 7–10. Goal: committed documents that hold project knowledge AI cannot derive from code, or can derive only at high token cost.

- **Glossary:** the project's domain terms; AI uses it to detect terms that conflict with the domain language.
- **ADRs:** one file per decision: why it was made and which options were rejected. A new ADR supersedes an old one; accepted ADRs change only their status lines.
- **Area documents:** the current state of one part of the project, kept in sync with the code.
- **`domain-docs` skill** (in `skills/draft/`): writes the glossary and ADRs and checks new terms and decisions against them.
- **`interview-with-docs` skill** (in `skills/draft/`): interviews the developer and records the result through `domain-docs`; AI may invoke it; the feature skills invoke it during discovery and planning.
- **Area skill:** creates area documents from code or by converting existing project documents; updates them during implementation.

Design work for steps 7–10 lives in `design/project-knowledge/`. Decided items: [DECISIONS.md](design/project-knowledge/DECISIONS.md).

### Phase 1: Skills

7. **Create the area skill.** Requires: nothing. Behavior: it creates an area document by scanning the code or by converting an existing project document; it updates an area document in the same work item that changes the documented area. Decide: what happens to the original document after conversion; whether implementation reaches the skill through the work item instruction, an `ASDLC.md` rule, or both; the rule for changes the plan did not foresee that make an area document stale. Done when: the skill is in `skills/draft/`.

### Phase 2: Integration

8. **Connect feature discovery.** Requires: nothing. Feature discovery runs `interview-with-docs` in place of `interview`, with the glossary as the write scope. Decide: how the glossary is written only after feature discovery's own confirmation, which replaces the interview's.
9. **Connect feature planning.** Requires: step 7. Feature planning runs `interview-with-docs` in place of `interview`, with the glossary and ADRs as the write scope, adds an area document update to each work item that changes a documented area, and adds an ADR status update to the work item that completes the implementation of a Planned ADR.
10. **Update `ASDLC.md`.** Requires: steps 8, 9. Add the index entries from `INDEX.md` to the Document Map and How to Use ASDLC, `domain-docs`, `interview-with-docs`, and the area skill to the Skill Map, and the ADR rules from `DECISIONS.md` and the rules decided in steps 7 and 9, within the 100-line limit.
