# Dispatching Parallel Agents

Use when you have multiple independent failures or tasks that can be worked on simultaneously by separate agents.

## Core Principle

Dispatch one agent per independent problem domain. Let them work concurrently.

## When It Works

- Multiple test failures that are truly independent (different files, unrelated causes)
- Separate features with no shared state
- Parallel research tasks

## When It Fails

- Failures are interconnected (fixing one may fix others)
- Agents need shared access to the same resources
- Tasks have ordering dependencies

## Process

1. **Group failures by domain** — categorize what's broken in each area
2. **Create focused tasks** — give each agent specific scope and constraints (e.g., "don't change other code")
3. **Run concurrently** — launch all agents simultaneously
4. **Review for conflicts** — check that fixes don't interfere when integrated

## Writing Effective Agent Prompts

Effective prompts are:
- **Narrowly focused** — one problem, not "fix all tests"
- **Self-contained** — include all necessary context
- **Specific about output** — say exactly what you need back

## Example

Instead of: "fix the failing tests"
Use: "Fix the failure in `agent-tool-abort.test.ts` only. Do not change any other files."
