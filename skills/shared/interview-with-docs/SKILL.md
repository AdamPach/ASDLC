---
name: interview-with-docs
metadata:
  version: "0.0.2"
description: "Interview the user about a topic, challenge the answers against the project's glossary and ADRs, and record the resulting terms and decisions in them. Use when an interview's result should be recorded in the glossary, the ADRs, or both."
disable-model-invocation: true
---

# Inputs

- Every input of `interview`.
- **Write scope:** Optional; pass it to `domain-docs`.

# Procedure

1. Run `domain-docs` with the interview as its source: step Read before the first question, and again when an answer reaches terms or decisions not read yet.
2. Run `interview`. Run `domain-docs` step Check on each answer:
   - Conflict → ask about it as the next interview question.
   - Decision qualifies for an ADR and the write scope includes ADRs → clarify the parts of the ADR the interview has not covered.
3. In each session summary, list the terms and ADRs to write; confirming the session accepts them.
4. Session confirmed → run `domain-docs` steps Write and Report. Write nothing before, including resolved terms.
