---
name: code-hygiene
description: >-
  Audits and cleans up codebases, declarative infra configs, inline comments,
  and all documentation using a three-tier filter and What/How/Why clarity.
  Use when auditing repo hygiene, pruning drifted/duplicate docs, or enforcing
  what/how/why clarity for AI agents.
---

# Code Hygiene: What / How / Why & Three-Tier Filter

Agents imitate existing patterns blindly. Code, configs, and surviving text must clearly show **What** (purpose), **How** (logic), and **Why** (constraints, past bugs, API quirks).

## Three-Tier Filter (All Docs, Configs & Comments)

- **Tier 1 — Implementation Explains It → Zero Text**: Write nothing (`README`, `AGENTS`, `docs/*`, ADRs, comments, docstrings) derivable from code/config. Remove directory trees/rosters, symbol lists, SSOT duplicates (digests/versions/defaults mirrored outside authoritative in-repo configs), stale codenames, dated PoC/benchmark logs, and history-only issue/changelog logs.
- **Tier 2 — Implementation-Coupled Context → Inline Comments**: Put concise `what/how/why` comments beside non-obvious code (races, ordering, quirks, trade-offs) and **declarative infra/gateway configs** (`compose*.yml`, `Caddyfile*`, `Dockerfile*`, edge proxies, CI/IaC — typeless files where agents break omitted fields, dual networks, header rewrites, or manual redirects). Prefer clarifying code and dropping comments.
- **Tier 3 — Implementation-Independent Context → Standalone Docs**: Keep only active invariants (external red lines, macro boundaries/motivation, check entrypoints). Default canonical home: `AGENTS.md` (agent invariants & check index) → `README.md` (human entry & manual runbooks) → `docs/*`|`references/*` (deep specs linked by upper docs). Move unimplemented roadmaps and unintegrated third-party vendor API fields/links to external notes (`Speculative`); keep active caller contracts and vendor-neutral portability boundaries.
- **Exemptions**: (1) Non-inferable CLI check entrypoints and non-IaC manual runbooks stay Tier 3 (cite base config; list target deltas only). (2) Cross-language specs stay Tier 3 beside optional single-language starter scripts (prune drifted snippets only). (3) Distributed `skills/*` & `strategies/*` retain self-contained runtime contracts/guardrails (audit internal dedup and source drift only). (4) Strict `.json` and `.env.example`/`*.example.*` templates are exempt from comment/default-duplication rules. (5) Critical invariants may coexist as Tier-3 macro red line + Tier-2 local `why`.

## Audit Workflow

1. **Inventory & Doc-Sync Gates**: List docs, source, and infra configs in scope. Scan `scripts/`, `tests/`, and CI for static tests locking doc headings, tool names, or flags (`KEEP [TEST-LOCKED]` or pair a gate update).
2. **Docs Triage**: Classify each block: `KEEP [Tier 3]`; `KEEP [TEST-LOCKED]`; `DEDUP [Tier 3]` (one canonical home; sync CLI flags & env contracts with scripts/`.env.example`); `DISTILL [Tier 3]` (condense dated PoC logs to undated invariants, else delete); `MIGRATE [Tier 2]` (move mechanics to inline comments without stripping Tier-3 invariants); `DELETE [Tier 1 / Drifted]`; `FLAG / MOVE OUT [Speculative]`.
3. **Code & Infra Audit**: `KEEP [Tier 2]` valid `why` comments; `DELETE` Tier-1 narration; `ADD / TIGHTEN` missing `why` (including typeless infra directives); `FLAG [Pattern]` opaque/inconsistent code and cross-file runtime mismatches (ports, networks, env names, flags).
4. **Triage Table First**: Output `Action | Tier / Scope | File:Line | Finding | Proposed Change` (`Tier 1`, `Tier 2`, `Tier 3`, `Pattern`, `Speculative`; omit/summarize unchanged `KEEP` rows). Confirm before destructive edits unless cleanup was directly requested.
5. **Verify**: Confirm zero stale refs, SSOT duplicates, speculative plans, or Tier-1 noise remain; run repo typecheck/lint/test/build checks.
