# Finishing a Development Branch

Use when development work is complete and ready to be merged, pushed, or closed out.

## Announcement

Say: "I'm using the finishing-a-development-branch skill to complete this work."

## Process

1. **Verify tests pass** — do not proceed with failing tests
2. **Detect environment** — normal repo vs. worktree vs. detached HEAD
3. **Determine base branch** — typically `main` or `master`
4. **Present options** to the user
5. **Execute user's choice** with appropriate git commands
6. **Cleanup workspace** only when applicable

## The Four Options (normal repos)

1. **Merge locally** — integrates work to base branch, removes worktree
2. **Push and create PR** — preserves worktree for iteration on feedback
3. **Keep as-is** — maintains branch and workspace for later handling
4. **Discard** — requires typed confirmation before permanent deletion

## Safety Rules

- Never proceed with failing tests
- Always get typed confirmation before discarding work
- Only remove worktrees the system created (under `.worktrees/` or similar paths)
- Never remove externally-managed workspaces
- Worktree cleanup only for merge or discard — never for PR creation or keep
