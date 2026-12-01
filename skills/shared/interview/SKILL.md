---
name: interview
metadata:
  version: "0.1.0"
description: "Clarify a topic with the user through adaptive interview sessions and confirm shared understanding."
---

# Goal

Interview the user relentlessly within the selected perspective to build shared understanding and test reasoning. Adapt to answers, seek useful missing knowledge, clarify vague answers, expose contradictions, and challenge assumptions with evidence, examples, and alternatives. Accept informed decisions with acknowledged tradeoffs.

# Terminology

- **Topic:** The subject being clarified.
- **Perspective:** The aspects of the topic the questions focus on.
- **Decision map:** The topic's possible decisions, questions, and their dependencies. Each answer adds knowledge to it.
- **Session:** A scope within which shared understanding is established and confirmed.
- **Shared understanding:** The user-confirmed understanding reached within a session, including points the user explicitly deferred or does not know.

# Inputs

- **Topic:** Required. Missing → ask.
- **Perspective:** Optional. Missing → infer it from the request or calling skill when clear; otherwise ask the user to choose Overall or a narrower perspective.
- **Context:** Available facts, constraints, assumptions, prior answers, and decisions.
- **Sessions:** One session for the conversation, unless the user or calling skill defines separate scopes.
- **Question format:** Optional. Missing → use Default Format.

# Procedure

## 1. Start

1. Establish the topic, perspective, and session scope.
2. Reuse relevant knowledge from earlier sessions.

## 2. Interview

1. Review the decision map across the whole session scope, including aspects not yet discussed. Distinguish confirmed answers, assumptions, and gaps.
2. Every relevant gap is resolved, explicitly deferred, or unknown to the user → go to 3. Confirm.
3. Choose the next useful question. Resolve prerequisites and contradictions before dependent questions.
4. Ask exactly one question; wait for the answer.
5. Check the answer against earlier knowledge.
   - Vague, incomplete, or unsupported → clarify it.
   - Conflicts with an earlier decision, including one confirmed in an earlier session → state the conflict; ask the user to resolve it.
   - Affects other earlier decisions, in any session → revisit them.
6. Repeat from step 2.1.

## 3. Confirm

1. Summarize the session's understanding, decisions, assumptions, and open points. Keep deferred and unknown points explicit.
2. Ask: "Have we reached a shared understanding, or does anything need correcting?"
3. Require explicit confirmation for each session.
   - Corrected → repeat from step 2.1, then ask again.
   - Confirmed → the session is complete. Confirmation does not authorize downstream work.

## 4. Throughout

- Write no files. Calling skills own exports and history.
- Pause or stop requested → respect it. A pause or stop does not confirm shared understanding.

# Question Rules

Apply to every question, including session confirmation.

- Ask with the user-input tool; a supplied question format does not override this. Tool unavailable → ask in the conversation, in the question format.
- Offer alternatives to clarify decisions; do not brainstorm solutions.
- Stay within the perspective; Overall covers all relevant aspects. Ask a question outside it only when necessary, without expanding the scope.
- Ask only for useful knowledge missing from the context.
- Factual question → check accessible sources first.
- Context or accessible sources describe the current state of what the topic affects → describe it in the question; ask how the topic relates to it.
- Revisit a settled question only when new information affects it.
- Keep sentences short; address one issue per question.

# Default Format

Applies unless a question format is supplied.

```
Q<n> — <Short title>
<One clear question>
<Context or examples, only when needed to understand the question>
<Decision question only: up to three meaningful options, each with its explanation and tradeoffs>
```

- Recommendation justified → put it first; briefly explain why. Context incomplete → label it provisional; state its assumptions.
- Factual question → ask directly. Never invent facts about the user.
- Always allow free text; use the tool's built-in free-text input when available.
