# {App name}

<!-- Rules file for AI coding agents. Write LAST — it indexes the other docs.
Shape (omit any section with nothing true to say; never an empty heading):
terse imperative lines, no prose beyond Orientation, no intro/summary.
A bare fact appears only as the reason for an instruction ("Exclude vendor/ from search — 60% of files").
A prohibition names the alternative ("Never call the DB client directly — use repos in src/repos/").
Only include what an agent would get wrong without being told; skip what manifests/CI already say.
Claude Code reads CLAUDE.md, not AGENTS.md — ensure CLAUDE.md contains `@AGENTS.md`. -->

{3–4 sentences: what this is, the stack, where planning and deeper docs live.}

## Docs

- Product & scope: [PRD.md](PRD.md)
- Domain terms: [GLOSSARY.md](GLOSSARY.md)
- Architecture, stack, folders: [ARCHITECTURE.md](ARCHITECTURE.md)
- Screen / feature → files: [APP_MAP.md](APP_MAP.md)
- Schema & migrations: [DATABASE.md](DATABASE.md)
- UI tokens & components: [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)
- Security rules: [SECURITY.md](SECURITY.md)
- Code conventions: [CODE_STYLE.md](CODE_STYLE.md)
- Testing: [TESTING.md](TESTING.md)
- Review rules: [REVIEW.md](REVIEW.md)
- Setup: [README.md](README.md)

## Policy

<!-- Hard rules: branching, versioning, release, privacy/data invariants, never-touch paths.
Enforced by names the lint, type, test, CI check or hook that fails when the rule breaks, or says `judgment` when nothing can.
Prefer enforcement in this order (adapted from pstack `correct`, MIT): architecture that makes the mistake impossible, then types, then a lint whose error names the fix, then a test. A prose rule here comes last and only for judgment calls: nothing fails when an agent skips it. -->

| Rule | Enforced by |
|---|---|
| | |

## Where things are

<!-- Entry points and "read X before touching Y" pointers. Screen and feature → file paths live in APP_MAP — link it, don't repeat them. -->

-

## Running and verifying

<!-- Exact commands + required tool versions; what must pass before "done". -->

-

## Conventions that differ from defaults

-

## Known pitfalls

-
