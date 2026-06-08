# Systematic Debugging

Use when investigating any bug, error, or unexpected behavior.

## Core Principle

**NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.**

Symptom-based solutions create more problems than they solve.

## Phase 1: Root Cause Investigation (Cannot be skipped)

- Read error messages carefully
- Reproduce the issue consistently
- Review recent changes
- Gather diagnostic evidence across system boundaries
- Trace data flow backward from the symptom

## Phase 2: Pattern Analysis

- Find working examples in the codebase
- Compare them completely against broken code
- Identify ALL differences, no matter how small
- Understand dependencies and assumptions

## Phase 3: Hypothesis and Testing

- Write a specific, concrete hypothesis about the root cause
- Test with minimal changes
- Adjust theory based on results
- Never add multiple fixes simultaneously

## Phase 4: Implementation

1. Create a failing test first
2. Implement a single targeted fix addressing the actual root cause
3. Verify results
4. If 3+ attempts fail — stop and reconsider the architecture

## Warning Signs

- "One more fix" after two failures = architectural problem, not an isolated bug
- Multiple failed fixes revealing different symptoms = systemic issue

## Why This Matters

- Systematic: 95% first-time success, 15-30 minutes
- Guessing: 40% success, 2-3 hours of thrashing
