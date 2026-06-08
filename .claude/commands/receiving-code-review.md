# Receiving Code Review

Use when processing feedback from a code reviewer.

## Core Principle

**Verify before implementing. Ask before assuming. Technical correctness over social comfort.**

## Protocol (5 Steps)

1. **Read completely** — read all feedback before responding to any of it
2. **Restate requirements** — confirm your understanding of what's being asked
3. **Verify against codebase** — check actual code conditions, not assumptions
4. **Evaluate technical soundness** — does the suggestion work for this codebase?
5. **Respond** — acknowledge with action or provide reasoned objection

## Forbidden Patterns

Do not say:
- "You're absolutely right!"
- "Great point!"
- Anything that performs agreement without verification

Demonstrate understanding through action, not words.

## Verification Requirements

For each suggestion, check:
- Is this technically appropriate for this codebase?
- Will it break existing functionality?
- Does the reviewer have full context?

If you lack full context on related items, do not implement partially.

## When Pushback Is Appropriate

Push back (with specific technical reasoning) when feedback would:
- Break existing functionality
- Lack necessary context
- Violate YAGNI (You Aren't Gonna Need It)
- Contradict established architectural decisions

## Implementation Approach

Implement changes individually, testing after each one.
