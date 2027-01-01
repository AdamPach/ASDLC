---
name: feature-plan
metadata:
  version: "0.3.0"
description: "Create or replan a feature's PLAN.md and ordered work items from its FEATURE.md through an interview with the user grounded in code facts; record qualifying decisions as ADRs and domain terms in the project's glossary. PLAN.md tracks which work items are done and which implementation decisions apply."
disable-model-invocation: true
---

# Goal

Turn a feature's `FEATURE.md` into `PLAN.md` and ordered work items. The user makes every implementation decision; business requirements never change. `PLAN.md` holds the feature's implementation state: which work items are done and which decisions apply. Decisions that qualify are recorded as ADRs, domain terms in the project's glossary.

# Terminology

- **Feature folder:** `docs/features/<short-name>/`; holds `FEATURE.md`, the feature's business description and the source of business requirements.
- **Code facts:** Current codebase state relevant to the feature or a decision: existing implementations of similar problems, what is used now, and the ADRs and area documents that apply, each with its file path.
- **Implementation decision:** An agreed choice of how to implement the feature: where it fits in the codebase, which libraries it uses, how data and interfaces change.
- **Work item:** One increment an AI agent implements and the user reviews as one pull request; numbered from 01 in split order.
- **Done work item:** A work item ticked in an existing `PLAN.md`.
- **Split:** The ordered list of work items.
- **Working product:** The project builds and starts; existing behavior and automated tests still work; the acceptance criteria of all work items implemented so far pass.
- **Acceptance criteria:** Observable outcomes the user checks manually to verify a work item.

# Procedure

Every step: business gap or contradiction in `FEATURE.md`, or a decision that would change a business requirement → report it, stop.

## 1. Start

1. Read `FEATURE.md`. Ask for the feature folder when unclear.
2. `FEATURE.md` has a Status line → report its open questions; stop.
3. `PLAN.md` exists in the feature folder → replan; apply Replan Rules throughout.

## 2. Explore

1. Read the area documents whose `Read when` or `Scope` in `docs/AREAS.md` relates to the feature.
2. Collect the code facts the feature touches: modules, patterns, libraries, data model, interfaces, tests.

## 3. Interview

1. Run `interview` as one session:
   - Topic: the feature.
   - Perspective: architecture and integration, libraries and technology, data and interfaces.
   - Context: `FEATURE.md`, code facts, and on replan, the existing `PLAN.md`, the ADRs it links, and work items.
   - Question format: the decision question format below, for decision questions.
2. Run `domain-docs` with the interview as its source and the glossary and ADRs as its write scope:
   - Step Read before the first question, and again when an answer reaches terms or decisions not read yet.
   - Step Check on each answer. Conflict → ask about it as the next interview question. Decision qualifies for an ADR → clarify the parts of the ADR the interview has not covered.
   - List the terms and ADRs to write in the session summary; confirming the session accepts them.
   - Session confirmed → steps Write and Report. Write nothing before, including resolved terms.
3. Before each decision question, collect the code facts it needs.
   - No relevant code facts other than ADRs → also collect research facts: patterns that fit the project's stack; search the web when the choice depends on current libraries, versions, or practices.
4. Put a recommended option first only when the facts support it.
5. Use the confirmed session's decisions as the implementation decisions.

Decision question format:

```
Question text:
  Code facts:
  - <fact> (<path>)
  Research facts:
  - <fact> (<URL> | known pattern)
  <one question>
Options (2–3):
  label: <approach> [(Recommended)]
  description: <how it works>; <tradeoff>; <reason, when recommended>
  preview: <file layout or code sketch>, when it helps
Free text: the tool's built-in input
```

Show the facts step 3 collected; omit an empty list.

## 4. Split

1. Split the feature into work items per the split rules; keep the reasoning for each work item boundary for the review.
2. Two or more splits meet the split rules and differ in scope or order → ask the user in the decision question format.
3. The split seems too long for one feature → explain why; the user chooses to continue or stop.

Split rules:
- **Vertical slice:** Default type. Adds user-observable behavior end to end, across every layer it needs.
- **Enabler:** Adds no user-observable behavior; prepares code for later work items. Use only when it leaves a working product, has its own acceptance criteria, and a vertical slice would otherwise fail Size. Place it directly before the first work item that needs it; state why it is needed.
- **Size:** One primary behavior or enabler goal, its own acceptance criteria, one pull request, reviewable in one sitting (roughly under an hour). Fails a check → split it.
- **Order:** Each work item continues from the previous ones, usually starting with the simplest complete path. Implementing work items in number order causes no dependency problems.
- **Working product:** Every work item leaves a working product and may expose its behavior. No feature flags, hidden entry points, or similar mechanisms.
- **Coverage:** Assign every behavior, business rule, permission, appearance requirement, and feature acceptance criterion in `FEATURE.md` to a work item, and every implementation decision to the work items that apply it. Plan nothing `FEATURE.md` does not require; changes to existing code count when a required behavior needs them.
- **Documentation:** Assign every documentation update the plan causes to a work item:
  - Planned ADR the plan implements → the work item that completes the implementation sets it to Accepted. The plan leaves part of it unimplemented → no work item does.
  - Area document → each work item that makes it wrong or incomplete updates it.
  - New part of the project, or a significantly changed part no area document covers → the work item that completes it documents it as an area.
  - Any other project document → each work item that makes it wrong updates it.
- **Complexity:** Rate each work item Small, Medium, or Large by implementation demand (difficulty and amount of change) to guide model choice.

## 5. Write

1. Replan → delete the files of unticked work items.
2. Write to the feature folder:
   - `PLAN.md` per this skill's [PLAN.md](PLAN.md) template.
   - One `work-items/NN-<short-name>.md` per new work item per this skill's [WORK-ITEM.md](WORK-ITEM.md) template. Write each so an AI agent can implement it in a new session from it and its linked documents.
3. Show the reasoning for each work item boundary in chat. Ask one review question: the preview shows `PLAN.md`; the question text lists the work item paths.
   - Like it → Report.
   - Wording change → edit, ask again.
   - Decision or split change → return to Interview or Split; rewrite the affected files; ask again.

## 6. Report

1. Report the saved paths, including the changed ADR and glossary files.

# Replan Rules

Apply when the feature folder already holds `PLAN.md`.

- Done work items and their files never change.
- Interview only about: requirements no existing work item covers, existing decisions `FEATURE.md` now contradicts, and existing decisions the user asks to revisit. Other existing decisions carry over unchanged.
- A changed decision that done work items implement → rework that behavior in new work items.
- Split the remaining work again, replacing unticked work items; number new work items after the last done work item. Code that unticked work items partly implemented counts as code facts.
- Coverage: done and new work items together cover `FEATURE.md`.
