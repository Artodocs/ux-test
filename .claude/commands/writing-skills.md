# Writing Skills

Use when creating new reusable agent skills or editing existing ones.

## Core Principle

Writing skills IS Test-Driven Development applied to process documentation.

Follow RED-GREEN-REFACTOR:
- **RED** — baseline test without the skill (confirm it fails)
- **GREEN** — write minimal documentation addressing specific failures
- **REFACTOR** — close loopholes, improve clarity

**Iron Law: No skill deployment without a failing test first.** Applies to new skills and any edits.

## Skill Structure

```yaml
---
name: skill-name
description: "Use when [triggering conditions only — never summarize workflow]"
---
```

- Description must start with "Use when..."
- List triggering conditions only — never summarize the workflow
- Inline content preferred; separate files only for heavy reference (100+ lines) or reusable tools

## Testing by Skill Type

- **Discipline-enforcing skills** — pressure scenarios with combined stressors
- **Technique skills** — application and variation scenarios
- **Pattern skills** — recognition and counter-example testing
- **Reference skills** — retrieval and gap testing

## Claude Search Optimization

Descriptions determine discoverability.

**Critical trap:** "When a description summarizes workflow, Claude may follow the description instead of reading the full skill content."

Write descriptions that trigger invocation, not that replace it.

## Common Pitfalls

- Narrative examples instead of reusable patterns
- Untested assumptions about clarity
- Creating multiple skills at once without testing each
- Generic labels lacking semantic meaning
- Multi-language dilution

Complete the full test checklist for each skill before deployment.
