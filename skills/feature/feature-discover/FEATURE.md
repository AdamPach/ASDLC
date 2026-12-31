# FEATURE.md Template

```markdown
# <Feature name>

Status: Not ready — <N open questions remain | interview in progress>

## Purpose and scope
<Outcome and intended users; relevant current behavior; exclusions.>

## Users and permissions
<Who can use the feature; what each can see or do.>

## Behavior
<Flows, business rules, information, edge cases, failures.>

## Appearance
<Intended appearance; links to mockups.>

## Acceptance criteria
<Checkable observable outcomes, including failure cases.>

## Open Questions

### <Question>
<Short context: what is known; why it is undecided.>
- <Option>: <consequences>
Affects: <links to affected sections>
```

- Status and Open Questions: only while not Ready.
- Open question → one line per known option, with its consequences.
- Omit Appearance when appearance is not covered. Add a section only for content that fits no other.
- State each requirement once, as confirmed behavior. Undecided behavior → link its open question.
- Requirements from reference files → restate them. Link a reference file only where it shows what prose cannot or holds further detail.
- Write plain business language for nontechnical readers: short sentences, glossary terms for domain concepts, no technical choices.
- Update → replace superseded decisions; remove resolved open questions.
