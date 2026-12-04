# Future Steps

Applies to: planning ASDLC work not yet started. Items are listed in the order they are to be done; each item states what it requires. Remove an item when it is done.

## Project Knowledge Documents

Applies to steps 6–10. Goal: committed documents that hold project knowledge AI cannot derive from code, or can derive only at high token cost.

- **Glossary:** the project's domain terms; AI uses it to detect terms that conflict with the domain language.
- **ADRs:** one file per decision: why it was made and which options were rejected. A new ADR supersedes an old one; accepted ADRs change only their status lines.
- **Area documents:** the current state of one part of the project, kept in sync with the code.
- **`domain-docs` skill** (in `skills/draft/`): writes the glossary and ADRs and checks new terms and decisions against them.
- **`domain-docs-interview` skill:** interviews the developer and records the result through `domain-docs`; AI may invoke it; the feature skills invoke it during discovery and planning.
- **Area skill:** creates area documents from code or by converting existing project documents; updates them during implementation.

Design work for steps 6–10 lives in `design/project-knowledge/`. Decided items: [DECISIONS.md](design/project-knowledge/DECISIONS.md).

### Phase 1: Skills

Steps 6 and 7 can be done in any order.

6. **Create the `domain-docs-interview` skill.** Requires: nothing. Behavior: it runs `interview` unchanged and records the result through `domain-docs`; it states how the two skills are used together. It has two uses: a feature skill invokes it with the feature's documents as source; the developer or AI invokes it about an existing project. AI may invoke it, so it is listed in the Skill Map. Decide: how `domain-docs`' checks feed the interview; whether `domain-docs` writes after each confirmed session or once after the interview; how an existing project is divided into sessions. Done when: the skill is in `skills/draft/`.
7. **Create the area skill.** Requires: nothing. Behavior: it creates an area document by scanning the code or by converting an existing project document; it updates an area document in the same work item that changes the documented area. Decide: what happens to the original document after conversion; whether implementation reaches the skill through the work item instruction, an `ASDLC.md` rule, or both; the rule for changes the plan did not foresee that make an area document stale. Done when: the skill is in `skills/draft/`.

### Phase 2: Integration

8. **Connect feature discovery.** Requires: step 6. Feature discovery invokes `domain-docs-interview` after the feature description is written.
9. **Connect feature planning.** Requires: steps 6, 7. Feature planning invokes `domain-docs-interview` after the plan is written, and adds an area document update to each work item that changes a documented area. Decide: whether implementation sets a Proposed ADR to Accepted through the work item instruction, an `ASDLC.md` rule, or both.
10. **Update `ASDLC.md`.** Requires: steps 8, 9. Add the index entries from `INDEX.md` to the Document Map and How to Use ASDLC, `domain-docs`, `domain-docs-interview`, and the area skill to the Skill Map, and the ADR rules from `DECISIONS.md` and the rules decided in steps 7 and 9, within the 100-line limit.
