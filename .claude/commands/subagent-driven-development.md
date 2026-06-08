# Subagent-Driven Development

Use when executing an implementation plan with mostly independent tasks inside a single session.

## Core Concept

Fresh subagent per task + two-stage review (spec then quality) = high quality, fast iteration.

Dispatch specialized agents for each task while you maintain coordination context.

## Per-Task Workflow

For every task:
1. **Implementation** — subagent builds, tests, and self-reviews
2. **Spec Review** — verify requirements are met
3. **Quality Review** — verify code standards are satisfied

Reviewers only approve when criteria are fully met. Implementers fix gaps and re-submit.

## When to Use

- Established plan with mostly independent tasks
- Tasks must stay within current session
- You need speed with maintained quality

## When Not to Use

- Tasks are tightly coupled
- Consider `using-git-worktrees` + sequential execution instead

## Critical Rules

- Never skip reviews
- Never proceed with unfixed issues
- Always complete spec review before quality review
- Answer subagent questions with complete information upfront
- If a subagent reports being blocked, re-dispatch with a more capable model — don't force repeated attempts
