<!-- Review-only instructions for Claude Code Review (managed GitHub app) and local /code-review.
Structure adapted from the Claude Code Review docs (code.claude.com/docs/en/code-review-customize).
Writing rules — strip ALL of these comments from the written file; every line in REVIEW.md is fed to the reviewer:
- Only rules that change review behavior. Project context stays in CLAUDE.md / AGENTS.md (the reviewer already reads them).
- Severity words are Code Review's own: Important, Nit, Pre-existing. Do not invent other labels.
- Name other docs in backticks (`SECURITY.md`), never as Markdown links: over 64 links makes the reviewer skip the whole file.
- No TBD, no Open questions section. Unknown rule → leave it out and report it in the skill's Finish step.
- Derive every rule from real project facts: SECURITY pre-merge checklist, DATABASE migration rules, TESTING rules, ARCHITECTURE boundaries, CODE_STYLE prohibitions, CI config.
- Read from the base/default branch, never from the PR. Nit cap, exclusions and severity lowering only apply when the default branch is protected.
- Omit any section with nothing true to say. -->

# Review instructions

## What Important means here

Reserve Important for changes that would {break behavior users rely on / leak data / corrupt or lose stored data / block a rollback or release}. Examples in this repo:

- {e.g. incorrect logic in `{core path}`}
- {e.g. query not scoped to the current user / missing RLS policy}
- {e.g. migration that is not backward compatible or edits a shipped migration}
- {e.g. secrets, tokens, or personal data in logs, errors, or analytics}

Style, naming, and refactoring suggestions are Nit at most.

## Cap the nits

Report at most {5} Nits per review. Skip nits entirely on files that only move or rename code.

## Do not report

- Anything CI already enforces: {lint `{cmd}`, format `{cmd}`, type check `{cmd}`}.
- Generated files: {`*.g.dart`, `src/gen/`, …} and lockfiles ({`pubspec.lock`, `package-lock.json`, …}).
- Test-only code that deliberately breaks production rules (fakes, fixtures, seeded data).
- {Vendored / third-party paths}.

## Always check

<!-- One line per repo rule that must be flagged on every PR. Each line cites the doc that owns the rule. -->

- {New input path (form, API, deep link, file import) is validated — `SECURITY.md`.}
- {No secrets or credentials in the diff — `SECURITY.md`.}
- {Bug fix ships with a regression test; new feature has tests at the right level — `TESTING.md`.}
- {Schema change ships as a new migration; shipped migrations are never edited — `DATABASE.md`.}
- {No import that breaks layer direction ({ui → data}) — `ARCHITECTURE.md`.}
- {New third-party SDK or network call is declared in `ARCHITECTURE.md` and privacy declarations.}
- {Version bumped in `{manifest}` when the PR ships a release.}

## Evidence bar

- Behavior claims need a `file:line` citation in the source, not an inference from a name.
- {In `{scripts/ or other low-stakes path}`, report only if near-certain and severe.}
