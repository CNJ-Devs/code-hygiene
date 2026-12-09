# code-hygiene

A lightweight Agent Skill for auditing and cleaning up codebases, declarative infra configs, inline comments, and documentation around AI agent readability.

## Why

Coding agents copy existing codebase patterns indiscriminately. If your codebase has drifted documentation, narration comments, or opaque workarounds, agents treat those patterns as the standard to imitate.

Good code for agents makes three things easy to see: **What** it does, **How** it works, and **Why** it exists or is shaped that way.

## Three-Tier Information Filter

1. **Tier 1 — Code explains it → No external text anywhere** (zero inline comments, zero docstrings, zero coverage in any document).
2. **Tier 2 — Code cannot explain it, coupled to implementation → Inline comments** directly beside code or declarative infra configs.
3. **Tier 3 — Implementation-independent, higher-level context → Standalone docs** (red lines, macro architecture, motivation, verification workflows).

## What It Produces

By default, `code-hygiene` audits docs, declarative infra configs, and comments read-only first — respecting any static doc-sync gates — and returns a `file:line` triage table (`Delete`, `Dedup`, `Distill`, `Migrate`, `Add`, `Flag`) before applying edits.

## Install

```sh
npx skills add CNJ-Devs/code-hygiene
```

Or link locally into `~/.agents/skills/code-hygiene` (or copy into `~/.claude/skills/code-hygiene`).

## Example Triggers

- *"Audit this repository with code-hygiene before our next feature."*
- *"Clean up drifted docs, infra config comments, and redundant prose across this repo."*
- *"Check whether our code clearly communicates what, how, and why."*

## License

[MIT](LICENSE)
