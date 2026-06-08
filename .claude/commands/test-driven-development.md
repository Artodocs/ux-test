# Test-Driven Development (TDD)

Use for all feature implementation and bug fixes.

## Core Rule

**NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST.**

If you write code before watching a test fail, delete it and start over. No exceptions.

## The Three-Phase Cycle

### RED
- Write a single test demonstrating the desired behavior
- Run it and confirm it fails with the expected error message

### GREEN
- Write only the minimal code necessary to make that test pass
- No over-engineering, no extra features

### REFACTOR
- Clean up: remove duplication, improve clarity
- All tests must stay green throughout

## Why Order Matters

- Tests written after implementation pass immediately — they prove nothing
- Tests-first discover edge cases before you're committed to an implementation
- Manual testing cannot be re-run systematically when code changes

## Common Rationalizations (All Wrong)

- "Tests after achieve the same goals" — No: afterward tests verify what you built, not what's required
- "I already manually tested it" — Manual testing can't be systematically re-run
- "Deleting hours of work is wasteful" — Unverified code is technical debt; sunk cost fallacy

## Red Flags — Stop Immediately If:

- You wrote code before a test
- Tests pass before implementation exists
- You can't explain what error message the failing test shows
- You're thinking "just this once"
