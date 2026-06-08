# Using Git Worktrees

Use when creating isolated workspaces for feature development to avoid disrupting the main working tree.

## Core Principle

Detect existing isolation first. Then use native tools. Then fall back to git. Never fight the harness.

## Process

1. **Detect existing isolation** — compare git directories to check if already in a worktree
2. **Create workspace** — prefer native tools over raw git commands
3. **Set up the project** — install dependencies appropriate to project type
4. **Verify clean baseline** — run tests; do not proceed if baseline fails without explicit permission

## Detection First

Always check if you're already in an isolated workspace before creating one.
**Never create nested worktrees** — this is the #1 mistake.

## Tool Preference Hierarchy

1. Native worktree tools (if available through your platform)
2. `git worktree` commands (only when no native option exists)

Using git commands when native tools are available creates phantom state your harness can't see or manage.

## Directory Selection Priority

1. Existing `.worktrees/` or `worktrees/` directory in project
2. Global legacy path at `~/.config/superpowers/worktrees/`
3. Default to `.worktrees/` at project root

**Critical:** Project-local directories must be verified as gitignored before creation.

## Dependency Installation

Run the appropriate command for your project type:
- Node.js: `npm install` / `yarn` / `pnpm install`
- Rust: `cargo build`
- Python: `pip install` / `poetry install`
- Go: `go mod download`
