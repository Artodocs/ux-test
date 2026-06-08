# Brainstorming

Use when starting any new feature, project, or significant change — before writing any code.

## Core Principle

Hard gate: **Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it.**

## Process

1. **Explore project context** — review existing files and documentation
2. **Offer visual companion** — if the topic involves visual questions, offer this as a separate message
3. **Ask clarifying questions** — one per message to understand purpose and constraints
4. **Propose 2-3 approaches** — with trade-offs and a recommendation
5. **Present design** — in sections scaled to complexity
6. **Write design doc** — save to `docs/superpowers/specs/YYYY-MM-DD-<topic>.md`
7. **Spec self-review** — check for placeholders, contradictions, and ambiguity
8. **User reviews spec** — await explicit approval before proceeding
9. **Invoke writing-plans** — the only next step after brainstorming completes

## Key Guidelines

- Design applies universally — even "simple" projects get formal design treatment
- Ask one question at a time, preferring multiple-choice formats
- Design for isolation — single-purpose units, clear interfaces, independent testability
- Terminal state is invoking **writing-plans only** — no other implementation skills follow brainstorming
