# Future Steps

Applies to: planning ASDLC work not yet started. Items are listed in the order they are to be done; each item states what it requires. Remove an item when it is done.

## Feature Discover Merge

- Merge `feature-discover-quick` and `feature-write` into one skill named `feature-discover`.
- It clarifies the feature only through an interview with the developer in chat; it generates no question documents.
- It writes one feature file, `feature.md`, in the feature's folder under `docs/features/`.
- While points are unresolved: `feature.md` has an Open Questions section and a Status line. When every point is resolved and the developer confirms: the skill removes both.
- Delete the document-based `feature-discover` (including `question-types/` and the interview-round template), `feature-discover-quick`, and `feature-write`.
- Open: whether the merged skill is created in `draft/` at version 0.0.1 or changes `feature/feature-discover` in place.

## Feature Plan Rework

- `feature-plan` creates a plan that records which parts of the feature are implemented and which are not, as `handoff` recorded implementation state before it was deleted.
- Remove the recommendation to push documents to the issue tracker from its Report.
- Open: how the plan records and updates implementation state.
- Requires: Feature Discover Merge, because `feature-plan` reads `feature.md`.
