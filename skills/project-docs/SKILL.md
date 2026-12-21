---
name: project-docs
description: Initialize a new or existing project with a full set of twelve project docs — AGENTS.md, PRD.md, GLOSSARY.md, ARCHITECTURE.md, DATABASE.md, DESIGN_SYSTEM.md, APP_MAP.md, SECURITY.md, CODE_STYLE.md, TESTING.md, REVIEW.md, README.md. Reads the codebase first, then asks the user clarifying questions to fill what the code cannot answer. Use when the user says "init project docs", "initialize project", "create AGENTS.md / PRD / architecture docs / app map / glossary", "define domain terms", "scaffold docs", "document this project", or invokes /project-docs. Also use to fill gaps, add docs missing from an older run, or sync/update/refresh these docs after code changes in a project that already has some ("update docs", "sync docs", "docs are stale").
---

# project-docs

Create or complete the twelve project docs at the project root, grounded in real code and real answers from the user. Never invent facts to fill a section.

Templates live in `templates/` next to this file (`~/.claude/skills/project-docs/templates/`). Read each template only when writing that doc. Structure adapted from BMAD-METHOD (MIT, github.com/bmad-code-org/BMAD-METHOD).

Writing guides live in `references/` next to this file. Read each only when writing:
- `references/writing-style.md` before writing any doc.
- `references/writing-for-agents.md` before writing `AGENTS.md` and `REVIEW.md`.

## Docs

| File | Purpose | Template |
|---|---|---|
| `PRD.md` | Problem, users, journeys, scope, non-goals, success | `PRD.md` |
| `GLOSSARY.md` | Domain terms, canonical names, words to avoid | `GLOSSARY.md` |
| `ARCHITECTURE.md` | Paradigm, boundaries, stack, decisions (AD-n), folder structure, routes/API | `ARCHITECTURE.md` |
| `DATABASE.md` | Tables, ERD, indexes, migrations, data lifecycle | `DATABASE.md` |
| `DESIGN_SYSTEM.md` | Tokens (YAML frontmatter), color, type, spacing, components, do/don't | `DESIGN_SYSTEM.md` |
| `APP_MAP.md` | Screens and user actions → the files that implement them (UI, handler, logic, data), shared components, state, feature dependencies | `APP_MAP.md` |
| `SECURITY.md` | Threat surface, secrets, auth, input validation, data privacy, vuln reporting | `SECURITY.md` |
| `CODE_STYLE.md` | Language rules, naming, structure, error handling, imports, lint/format | `CODE_STYLE.md` |
| `TESTING.md` | Test pyramid, frameworks, commands, coverage target, what to test | `TESTING.md` |
| `REVIEW.md` | Review-only rules for Claude Code Review and `/code-review`: what is Important, nit cap, skips, always-check | `REVIEW.md` |
| `README.md` | What it is, setup, env vars, run, build, deploy | `README.md` |
| `AGENTS.md` | Rules for AI coding agents; indexes every other doc | `AGENTS.md` |

## Workflow

### 1. Detect mode

- **Existing project** (has source, manifest, or git history): scan before asking anything.
  - Manifests: `package.json`, `pubspec.yaml`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `go.mod`, `composer.json`, `Gemfile`, `build.gradle*`, lockfiles.
  - Structure: top 2–3 levels of the source tree, entry points, router/route files.
  - Data: schema/migration files (Prisma, Drift, SQL, Supabase, ORM models).
  - Design: theme files, Tailwind config, CSS variables, font assets.
  - Quality: lint/format config, test dirs + framework, CI workflows, `.env.example`.
  - Existing docs: every doc in the table above plus `CLAUDE.md`, `CONTRIBUTING.md`, `docs/`. Any doc from the table already present → follow **Refresh mode** (end of file) instead of steps 2–7.
  - If the project has a knowledge graph or codemap (e.g. `graphify-out/`), query it first.
- **New project** (empty or near-empty dir): no scan. Go straight to questions.

Play back in 3–6 bullets what the scan settled (stack, DB, structure, test setup) so the user can correct it before questions start.

### 2. Never overwrite

- Doc missing → create from template.
- Doc exists → read it, keep everything the user wrote, fill only missing sections. Show the user the list of sections to add/change and get a yes before writing.
- Never delete or rewrite user content without explicit approval.

### 3. Ask — only what code cannot answer

Two kinds of question. Batch them in rounds; skip any question already answered by the scan or an earlier answer.

**Open questions → plain text prompt** (one message, user answers freely, brain-dump style). Ask before proposing anything so answers are not anchored:
- What is this app, who is it for, what problem does it solve for them?
- The main journey(s): who starts where, what do they get at the end?
- What is explicitly NOT in scope / will never be built?
- What does success look like when this ships — how will you know?
- Which words in this project mean something specific (entities, statuses, roles)? Any terms people use loosely or in two ways?

**Discrete choices → AskUserQuestion tool.** Limits: 1–4 questions per call, 2–4 options each, `header` ≤12 chars, put recommended option first with "(Recommended)". User can always pick "Other". Typical rounds (ask only those still open):
- Round A — Platform & stack: platform (web/mobile/desktop/CLI/API), framework, language, hosting/deploy target.
- Round B — Data & auth: database (none/SQLite/Postgres/Supabase/Firebase/…), auth method (none/email+password/OAuth/magic link), offline/sync needs, data leaving device or not.
- Round C — Design: design posture (none/ad-hoc, component library delta e.g. shadcn/MUI/Material, custom brand), light/dark, brand color/font if any, accessibility target (basic legibility / WCAG AA).
- Round D — Quality: test framework, coverage target, E2E tool, lint/format tool, CI provider, code review (Claude Code Review GitHub app / local `/code-review` only / none) and nit cap (default 5).

Stop asking when every doc can be written with no invented facts. Max ~4 rounds; leftover unknowns become TBDs (step 4), not more questions.

### 4. Unknowns → TBD, never invented

- Exception: `REVIEW.md` gets no `TBD` and no `## Open questions` — the reviewer reads every line as an instruction. Leave unknown rules out and list them in the Finish report.
- Anything else not from code or the user: write `TBD` inline and add an entry to that doc's `## Open questions` (`OQ-n — question — who decides`).
- Proposals (e.g. a suggested color, a suggested index) are allowed only when marked `(proposed — confirm)`.
- Verify any pinned library/framework version from the manifest or lockfile, not memory.

### 5. Confirm skips

A doc may not apply (no DB → `DATABASE.md`; CLI/API with no UI → `DESIGN_SYSTEM.md`; no code yet → `APP_MAP.md`, created on the first refresh once code exists; no domain-specific terms → `GLOSSARY.md`). Ask before skipping. If skipped, either omit the file or write a one-line `N/A — <reason>` file — user's choice. Omit template sections that have nothing true to say; never leave empty headings.

### 6. Write order

PRD → GLOSSARY → ARCHITECTURE → DATABASE → DESIGN_SYSTEM → APP_MAP → SECURITY → CODE_STYLE → TESTING → REVIEW → README → AGENTS (last, it links all others). Later docs cite earlier ones by relative link instead of repeating content (e.g. TESTING links ARCHITECTURE for folder layout).

Doc rules:
- Terse. Bullets and tables over prose. Imperative lines for rules ("Use X", "Never Y — use Z instead").
- One fact lives in one doc; others link to it.
- Other docs use the GLOSSARY canonical term for each concept, never an `_Avoid_` word.
- Record an `AD-n` in ARCHITECTURE only when the decision is (1) hard to reverse, (2) surprising to a future reader without context, and (3) the result of a real trade-off. Fails any one → leave it out.
- Diagrams in mermaid (` ```mermaid `): ERD in DATABASE, system/dependency flowchart in ARCHITECTURE, journey flowchart in PRD when it branches.
- `APP_MAP.md` lists only files that exist — check every path with Glob before writing. Screens and the action → file trace live there; ARCHITECTURE keeps the endpoint list, AGENTS links to APP_MAP instead of repeating screen paths.
- `SECURITY.md` must keep a `## Reporting a vulnerability` section — GitHub shows this file as the repo's security policy.
- `REVIEW.md` holds only rules that change review behavior; project context stays in AGENTS.md/CLAUDE.md, which the reviewer already reads. Derive it from the docs written before it (SECURITY pre-merge checklist, DATABASE migration rules, TESTING rules, ARCHITECTURE boundaries, CODE_STYLE prohibitions, CI checks). Use Code Review's severity words only: Important, Nit, Pre-existing. Name other docs in backticks, never as Markdown links (over 64 links → whole file skipped). Strip all template comments.
- Seed SECURITY / CODE_STYLE / TESTING from the user's global rules if present (`~/.claude/rules/common/security.md`, `coding-style.md`, `testing.md`), then make them project-specific (real commands, real tools, real paths). Do not copy generic rules that don't apply to this stack.

### 7. Wire AGENTS.md into Claude Code

Claude Code reads `CLAUDE.md`, not `AGENTS.md`. Always:
- No `CLAUDE.md` → create one containing exactly `@AGENTS.md`.
- `CLAUDE.md` exists → ask, then add an `@AGENTS.md` import line at the top. Do not duplicate content between them; if CLAUDE.md already holds rules that belong in AGENTS.md, offer to move them.

### 8. Finish

- List files created / updated / skipped.
- List all open `TBD` / `OQ-n` items across docs, grouped by doc.
- If `REVIEW.md` was written: tell the user Code Review reads it from the default branch (not the PR), and nit cap / skips / severity lowering only apply once the default branch is protected.
- Do not commit unless the user asks.

## Refresh mode

Use when the project already has any of these docs and the user asks to update, refresh, sync or re-run. Goal: docs match the code as it is now, and every doc in the table exists. Never re-ask questions the docs already answer.

1. **Inventory.** Check every doc in the Docs table. Missing doc (e.g. `REVIEW.md` or `APP_MAP.md`, added in a later skill version) → create it via steps 3–6 for that doc only, using the existing docs as input.
2. **Find what changed.** Per existing doc, baseline = `git log -1 --format=%H -- <doc>`. List code changed since: `git diff --name-status <baseline>..HEAD`, plus `git status --porcelain` for uncommitted work, plus `git log --oneline <baseline>..HEAD` for intent (features, version bumps). No git or doc never committed → treat every doc as stale and rescan in full.
3. **Map changes to docs.** Rescan the changed areas (step 1 scan list) and check which docs they touch:

   | Change | Docs to check |
   |---|---|
   | Manifest, lockfile, app version bump | ARCHITECTURE (stack, versions), README (setup, version), AGENTS (stack) |
   | New/renamed folders, routes, entry points, services | ARCHITECTURE, APP_MAP, AGENTS |
   | Schema, migrations, models | DATABASE, SECURITY (data privacy) |
   | Theme, Tailwind, CSS vars, fonts, new shared components | DESIGN_SYSTEM, APP_MAP (shared components) |
   | Lint/format config | CODE_STYLE |
   | Test dirs, test framework, CI workflows | TESTING, REVIEW |
   | `.env.example`, auth, new external services or APIs | README (env vars), SECURITY |
   | New user-facing features or removed ones | PRD (scope, journeys), APP_MAP, README |
   | Build, release, deploy scripts | README, ARCHITECTURE |
   | New entities, statuses, enums, renamed domain types | GLOSSARY, DATABASE |

4. **Check claims, not just diffs.** For every doc, verify concrete claims still hold even outside the diff: paths exist, commands exist in scripts/Makefile, versions match the lockfile, tables/columns match the schema, AGENTS.md indexes every doc that exists, `CLAUDE.md` imports `@AGENTS.md`, relative links resolve, every `_Avoid_` word is absent from the other docs. Resolve any `TBD` / `OQ-n` the code now answers.
5. **Template drift.** Compare each doc's headings with its current template. A section the template gained since → fill it only if code or existing docs give true facts; else leave it out (or `TBD` + `OQ-n`, never in REVIEW.md).
6. **Propose.** One change list grouped by doc: `doc — section — docs say X — code says Y — proposed edit`. Mark which come from new code vs. stale claims vs. new sections. Ask only for decisions code cannot settle (e.g. a feature removed on purpose or by accident?). Apply only after approval; keep all user-written content not contradicted by code.
7. **Finish** as in step 8, plus list docs that were already current.

A finding the reviewer keeps raising wrongly (or keeps missing) → propose a `REVIEW.md` rule.

A rule an agent keeps breaking whose AGENTS.md Policy row says `judgment` → propose a check for it (lint, type, test, CI check or hook) and name it in Enforced by.
