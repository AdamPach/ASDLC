---
name: feature-discover
metadata:
  version: "0.2.0"
description: "Create or update a feature's FEATURE.md through one chat interview with the user and record its domain terms in the project's glossary. Clarify business purpose, product behavior, and edge cases; keep unanswered points as open questions until the feature is ready."
disable-model-invocation: true
---

# Goal

Produce one `FEATURE.md` that describes how a feature works from the business perspective, completely and consistently, through one chat interview with the user. Keep points the user cannot answer as open questions until they are resolved. Record the feature's domain terms in the project's glossary. Leave technical choices for later.

# Terminology

- **Feature folder:** `docs/features/<short-name>/`; lowercase, hyphenated.
- **Reference file:** A file the user provides as input for the feature.
- **Open question:** A product decision the user cannot make in the session.
- **Ready:** The Readiness Review passes, no open questions remain, and the user has explicitly confirmed.

# Procedure

## 1. Start

1. Determine the mode from the request; ask when unclear.
   - Create → new feature folder.
   - Update → existing `<feature folder>/FEATURE.md`; read it.

## 2. Interview

1. Run `interview` as one session:
   - Topic: the feature.
   - Perspective: business purpose and product behavior, including edge cases; not implementation.
   - Context: the request, reference files, and in Update, `FEATURE.md`.
2. Run `domain-docs` with the interview as its source and the glossary as its write scope:
   - Step Read before the first question, and again when an answer reaches terms or decisions not read yet.
   - Step Check on each answer. Conflict → ask about it as the next interview question.
   - Write nothing before step 4, including resolved terms.
3. Update → check the terms in `FEATURE.md` against the glossary; start with new information, open questions, and missing or conflicting terms.
4. Reference file provided → read it; skip questions it answers; clarify gaps and conflicts it raises.
5. User cannot decide → record an open question; move on.
6. Requirement contradicts an ADR → do not ask to resolve it; keep it for the report.
7. User asks to save → write per steps 4.2 and 4.3, Status reason "interview in progress"; leave the glossary unchanged; continue.
8. User stops → end without writing.
9. End the interview where it would present its session summary; step 3 replaces the summary and its confirmation.

## 3. Review and confirm

1. Run the Readiness Review on the understanding to be written.
   - Unresolved area the user can clarify → return to 2.
   - Unresolved area the user cannot clarify → record an open question.
2. Update with no change to `FEATURE.md` or the glossary → list the open questions; end without writing.
3. Present the decisions, the terms to write to the glossary, open questions, and review result; ask whether they are correct. Leave out terms that depend on an open question.
   - Corrections → apply; repeat from 3.1.
   - Explicit confirmation → 4. Silence or ambiguous replies do not confirm.

## 4. Write

1. Run `domain-docs` steps Write and Report for the confirmed terms.
2. Copy reference files that `FEATURE.md` links from outside the repository into `<feature folder>/references/`; link repository files in place.
3. Write `<feature folder>/FEATURE.md` per this skill's [FEATURE.md](FEATURE.md) template.
   - Ready → without Status and Open Questions.
   - Not ready → with both.

## 5. Report

1. Report the `FEATURE.md` path, whether it is Ready, and the changed glossary files.
2. Not ready → list the open questions; rerun in Update mode once they are answered.
3. Update changed requirements and the feature folder contains an implementation plan → state that the plan may be outdated.
4. Requirements contradict an ADR → list each with its ADR; implementation planning resolves them.

# Readiness Review

Assess the whole understanding to be written, including behavior the interview did not cover. Mark each area:
- Resolved: defined, consistent with other areas and reference files, no unconfirmed assumption.
- Not applicable: state why.
- Unresolved: state what is missing, ambiguous, or contradictory.

Areas:
- **Purpose and scope:** intended users, outcome, included behavior, exclusions.
- **Flows:** triggers, normal and alternative paths, failures, recovery.
- **Business rules and information:** entities, fields, validation, relationships, state changes.
- **Access:** who can use the feature; what each can see or do.
- **Experience and constraints:** appearance, interactions, accessibility, product limits.
- **Verifiable outcomes:** observable behavior that distinguishes correct from incorrect results.

Passes when every area is Resolved or Not applicable. Show the result in chat only; never write it to `FEATURE.md`.
