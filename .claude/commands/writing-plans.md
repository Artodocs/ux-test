# Writing Plans

Use when creating implementation plans for multi-step development tasks.

## Announcement

Say: "I'm using the writing-plans skill to create an implementation plan."

## Plan Structure

### Header
- Goal
- Architecture overview
- Tech stack

### Tasks
Organized by component. Each task includes:
- Exact file paths
- Complete code blocks (no placeholders)
- Specific commands to run
- Expected output

## Task Granularity

Each task should take **2-5 minutes** and follow TDD patterns:
1. Write failing test
2. Verify it fails with expected error
3. Implement
4. Verify tests pass
5. Commit

## Quality Gates

Before finalizing the plan:
- Map file structure before decomposing into tasks
- Eliminate all placeholders ("TBD", "add validation", vague references)
- Ensure type/method consistency across tasks
- Self-review against spec coverage

## Output

Save to: `docs/superpowers/plans/YYYY-MM-DD-<feature>.md`

Then offer execution choices:
1. **Subagent-driven** — fresh agent per task (higher quality)
2. **Inline** — batch execution with checkpoints

## Audience

Write as if the implementer has strong coding fundamentals but zero codebase context. Include exact paths, complete implementations, and expected command output.
