# Agent-First Codebase Conventions

A project imports this file when its code is maintained mainly by agents. Optimize
the code for how reliably an agent can find, understand and safely change it, not
for human brevity or elegance.

## Navigability
- Name files, modules, functions and identifiers descriptively and specifically, so
  that a grep for the concept finds them. Avoid abbreviations and generic names
  like `utils`, `helpers`, `manager` or `data`.
- Use one concept per file or module. Keep files small enough to read whole.
- Follow a predictable layout and repeat established patterns. When adding
  something, copy the shape of its nearest existing sibling.
- Put tests next to the code they cover, or mirror the source tree exactly.

## Explicitness
- Prefer explicit, boring code to clever code. Avoid metaprogramming, dynamic
  dispatch by string, monkey-patching, implicit registration and deep inheritance.
- Annotate types fully on public functions and data structures. Prefer typed
  records (dataclasses, structs, schemas) to loose dicts or maps.
- Wire configuration and dependencies explicitly. No hidden globals or
  side effects at import time.
- Keep one source of truth for each constant, schema or rule, and point to it
  instead of duplicating it.

## Contracts and context
- Start each module with a short docstring: what it owns, what it must not do, and
  where related code lives.
- Document invariants, preconditions and non-obvious "why" next to the code they
  govern. Skip comments that only restate the code.
- Make errors actionable: say what failed, the relevant values (with secrets
  redacted) and the likely fix.

## Safe change
- Every behavior an agent might change needs a fast, deterministic test that
  pins it down.
- Give scripts and tools a non-interactive mode, clear exit codes, and
  machine-readable output where useful.
- Keep verification to one obvious command per scope, documented in the project
  CLAUDE.md.
- Prefer additive, reversible changes. Mark deprecated paths clearly and remove
  them once nothing uses them.
