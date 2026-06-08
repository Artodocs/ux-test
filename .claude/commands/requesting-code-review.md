# Requesting Code Review

Use after completing each task in subagent-driven development, after major features, and before merging to main.

## When to Request (Mandatory)

- After each task in subagent-driven development
- After completing a major feature
- Before merging to main

## When to Request (Optional)

- When facing implementation challenges
- Before significant refactoring
- After bug fixes

## Process

1. **Get git identifiers** — commit hash, branch name
2. **Dispatch a reviewer subagent** using the Task tool with precisely crafted context
3. **Respond to feedback** using the `receiving-code-review` skill

## Reviewer Context

Provide reviewers with:
- The specific commits or diff to review
- The goal / spec the code is meant to satisfy
- Any known constraints

**Never send your session history** — reviewers get focused context only.

## Handling Results

- **Critical issues** — fix immediately before proceeding
- **Important issues** — fix before merging
- **Minor issues** — note for later

Challenge reviewer conclusions when you have valid technical justification.

## Red Flags to Avoid

- Dismissing changes as "too simple to review"
- Ignoring critical findings
- Moving forward with unfixed important issues
