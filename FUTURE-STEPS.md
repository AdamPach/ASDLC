# Future Steps

Applies to: planning ASDLC work not yet started. Items are listed in the order they are to be done; each item states what it requires. Remove an item when it is done.

## Project Knowledge Documents

Applies to steps 1–10. Goal: committed documents that hold project knowledge AI cannot derive from code, or can derive only at high token cost.

- **Glossary:** the project's domain terms; AI uses it to detect terms that conflict with the domain language.
- **ADRs:** one file per decision: why it was made and which options were rejected. A new ADR supersedes an old one; accepted ADRs are not edited.
- **Topic documents:** the current state of one cross-cutting area of the project, kept in sync with the code.
- **Decision skill:** maintains the glossary and ADRs; invoked by the feature skills during discovery and planning.
- **Topic skill:** creates topic documents from code and updates them during implementation.

### Phase 1: Document design

Steps 2–4 can be done in any order after step 1.

1. **Choose locations.** Requires: nothing. Decide the folder and file naming of the glossary, ADRs, and topic documents. Done when: every document type has a fixed location.
2. **Design the ADR template.** Requires: step 1. Decide: the fields; the status values; how supersession is recorded; whether an ADR written at planning starts as Proposed and becomes Accepted when its work item is done, and who changes the status; which plan decisions become ADRs (proposed rule: those constraining work beyond their feature). Done when: the template file exists.
3. **Design the glossary format.** Requires: step 1. Decide: the entry fields (term, definition, avoided synonyms, code identifiers that differ from the term); whether one term may have more than one meaning in the same project. Done when: the format file exists.
4. **Design the topic document format.** Requires: step 1. Decide: content limits, how to link to code locations instead of copying logic, how to link to ADRs, and the writing style. Done when: the format file exists.
5. **Design the index.** Requires: steps 2–4. Decide: how AI finds the document its task needs, including a "read when" line per document; the single `ASDLC.md` Document Map entry that points to the index. Done when: the index format and the `ASDLC.md` entry text exist.

### Phase 2: Skills

Steps 6 and 7 can be done in any order after step 5.

6. **Create the decision skill.** Requires: steps 2, 3, 5. Behavior: it checks new knowledge from the chat and feature documents against the glossary and ADRs; it asks only about conflicts and gaps; it uses `interview` unchanged; it has a standalone mode that interviews the developer about an existing project. Decide: whether only the developer or also AI invokes the standalone mode. Done when: the skill is in `skills/draft/`.
7. **Create the topic skill.** Requires: steps 4, 5. Behavior: it creates a topic document by scanning the code; it updates a topic document in the same work item that changes the documented area. Decide: whether implementation reaches the skill through the work item instruction, an `ASDLC.md` rule, or both; the rule for changes the plan did not foresee that make a topic document stale. Done when: the skill is in `skills/draft/`.

### Phase 3: Integration

8. **Connect feature discovery.** Requires: step 6. Feature discovery invokes the decision skill after the feature description is written.
9. **Connect feature planning.** Requires: steps 6, 7. Feature planning invokes the decision skill after the plan is written, and adds a topic document update to each work item that changes a documented area.
10. **Update `ASDLC.md`.** Requires: steps 8, 9. Add the index entry to the Document Map, both skills to the Skill Map, and the rules decided in steps 2 and 7, within the 100-line limit.
