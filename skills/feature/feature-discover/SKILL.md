---
name: feature-discover
metadata:
  version: "0.0.2"
description: "Create or update a feature's FEATURE.md through one chat interview with the user. Clarify business purpose, product behavior, and edge cases; keep unanswered points as open questions until the feature is ready."
disable-model-invocation: true
---

# Goal

Produce one `FEATURE.md` that describes how a feature works from the business perspective, completely and consistently, through one chat interview with the user. Keep points the user cannot answer as open questions until they are resolved. Leave technical choices for later.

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
2. Update → start with new information and open questions.
3. Reference file provided → read it; skip questions it answers; clarify gaps and conflicts it raises.
4. User cannot decide → record an open question; move on.
5. User asks to save → write per step 4, Status reason "interview in progress"; continue.
6. User stops → end without writing.
7. End the interview where `interview` would present its session summary; step 3 replaces its confirmation.

## 3. Review and confirm

1. Run the Readiness Review on the understanding to be written.
   - Unresolved area the user can clarify → return to 2.
   - Unresolved area the user cannot clarify → record an open question.
2. Update with no change → list the open questions; end without writing.
3. Present the decisions, open questions, and review result; ask whether they are correct.
   - Corrections → apply; repeat from 3.1.
   - Explicit confirmation → 4. Silence or ambiguous replies do not confirm.

## 4. Write

1. Copy reference files that `FEATURE.md` links from outside the repository into `<feature folder>/references/`; link repository files in place.
2. Write `<feature folder>/FEATURE.md` per this skill's [FEATURE.md](FEATURE.md) template.
   - Ready → without Status and Open Questions.
   - Not ready → with both.

## 5. Report

1. Report the `FEATURE.md` path and whether it is Ready.
2. Not ready → list the open questions; rerun in Update mode once they are answered.
3. Update changed requirements and the feature folder contains an implementation plan → state that the plan may be outdated.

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
