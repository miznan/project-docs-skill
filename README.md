# project-docs — Claude Code skills

Two [Claude Code](https://claude.com/claude-code) skills in one install:

- **`/project-docs`** writes and maintains a full set of project docs.
- **`/bug-fix-loop`** fixes reported bugs with separate tester, programmer and verifier agents. See [bug-fix-loop](#bug-fix-loop).

## project-docs

Sets up a full set of twelve project docs for a new or existing project. It reads your codebase first, then asks you only what the code can't answer. Nothing is invented: every unknown becomes a `TBD` with an open question.

```
├── AGENTS.md          # Rules, tech stack & conventions for AI coding agents
├── PRD.md             # Product requirements, user journeys & non-goals
├── GLOSSARY.md        # Domain terms, canonical names & words to avoid
├── ARCHITECTURE.md    # System diagram, stack, decisions, routes & folder structure
├── DATABASE.md        # Schema, ERD, indexes & migrations
├── DESIGN_SYSTEM.md   # UI tokens, colors, typography & component rules
├── APP_MAP.md         # Screens & user actions → the files that implement them
├── SECURITY.md        # Threat surface, secrets, data privacy & vuln reporting
├── CODE_STYLE.md      # Naming, structure, error handling, lint/format
├── TESTING.md         # Test pyramid, commands, coverage, E2E journeys
├── REVIEW.md          # Review rules for Claude Code Review & /code-review
└── README.md          # Setup, env vars & quickstart
```

## Install

macOS, Linux, or Windows (Git Bash):

```bash
curl -fsSL https://raw.githubusercontent.com/miznan/project-docs-skill/main/install.sh | bash
```

Or from a clone:

```bash
git clone https://github.com/miznan/project-docs-skill.git
bash project-docs-skill/install.sh
```

The skills install to `~/.claude/skills/project-docs` and `~/.claude/skills/bug-fix-loop` (or under `$CLAUDE_CONFIG_DIR/skills/`). Restart Claude Code or run `/clear`, then run `/project-docs` or `/bug-fix-loop` in any project.

To uninstall: `rm -rf ~/.claude/skills/project-docs ~/.claude/skills/bug-fix-loop`.

### Update

Run the same install command again. It overwrites the skill files in place. Then restart Claude Code or run `/clear`.

Projects documented with an older version pick up new docs on the next run. In the project, run `/project-docs` (or say "update the project docs"). Refresh mode adds any doc that is missing, such as `REVIEW.md` or `APP_MAP.md`, and syncs the existing docs with the code.

## What project-docs does

1. **Detects the mode.**
   - Existing project: scans manifests, the source tree, schema and migrations, theme files, lint/test/CI config, and existing docs, then plays back what it found so you can correct it.
   - New project: goes straight to questions.
2. **Asks only what the code can't answer.**
   - Open questions (problem, users, journeys, non-goals, success, domain terms) as one free-form prompt.
   - Fixed choices (stack, DB, auth, design posture, test tools) as multiple-choice rounds. At most ~4 rounds.
3. **Never overwrites.**
   - Missing docs are created from templates.
   - Existing docs only get missing sections, after you approve the change list.
4. **Never invents.**
   - Unknowns become `TBD` plus an `OQ-n` open question.
   - Suggestions are marked `(proposed — confirm)`.
   - Versions come from the lockfile or manifest, not memory.
5. **Asks before skipping.** It confirms before leaving out a doc that doesn't apply, such as `DATABASE.md` for an app with no DB.
6. **Writes in dependency order:** PRD → GLOSSARY → ARCHITECTURE → DATABASE → DESIGN_SYSTEM → APP_MAP → SECURITY → CODE_STYLE → TESTING → REVIEW → README → AGENTS. Later docs link to earlier ones instead of repeating them.
7. **Wires AGENTS.md into Claude Code.** Claude Code reads `CLAUDE.md`, so the skill creates or updates it with an `@AGENTS.md` import.
8. **Finishes with a report:** files created, updated and skipped, plus every open question grouped by doc.

**Refresh mode:** run it again on a documented project, for example after a feature or a version bump when nobody updated the docs.
- Adds any doc that is missing, using the existing docs as input.
- Uses git to find the code that changed since each doc was last committed, and maps it to the docs it affects: dependencies to ARCHITECTURE, migrations to DATABASE, CI to TESTING, and so on.
- Checks every concrete claim even outside the diff: paths, commands, versions, tables and links.
- Fills sections added to the templates since the doc was written, if the code gives true facts for them.
- Proposes one change list grouped by doc and applies it only after you approve it.

`REVIEW.md` tunes Claude's code review: what counts as Important, a nit cap, paths to skip, and repo rules to check on every PR. Local `/code-review` (Claude Code v2.1.333+) reads it, and so does the managed [Claude Code Review](https://code.claude.com/docs/en/code-review) GitHub app (Team/Enterprise). The app reads it from the default branch, and only applies nit caps and skips when that branch is protected.

If you keep global rules in `~/.claude/rules/common/` (`security.md`, `coding-style.md`, `testing.md`), the skill seeds `SECURITY.md`, `CODE_STYLE.md` and `TESTING.md` from them, made specific to each project.

## bug-fix-loop

Run `/bug-fix-loop` with a bug report, an audit or a list of bugs. It works in any project or stack:

1. The tester proves each bug with a failing test. Bugs it cannot reproduce leave the batch.
2. The programmer fixes only the proven bugs.
3. The verifier reviews the whole change and runs lint and all tests.
4. The tester repeats the same tests, tries other ways to trigger each bug, and adds E2E regression tests.
5. Claude commits and updates the pull request. It never merges.

A failed review or test sends the work back to the agent that owns the file, for up to three rounds per bug.

## Repo layout

```
skills/bug-fix-loop/
└── SKILL.md           # workflow Claude follows
skills/project-docs/
├── SKILL.md           # workflow Claude follows
├── templates/         # one skeleton per doc
└── references/        # writing guides read before writing docs
install.sh             # self-contained installer (generated)
build.sh               # regenerates install.sh from skills/
```

To change a skill, edit its folder in `skills/`, then run `bash build.sh` and commit both.

## Credits

The PRD, architecture, design-system and agent-rules structures are adapted from [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) (MIT). This project is not affiliated with or endorsed by BMad Code, LLC.

The app-map layout (screens table and action → file trace) is inspired by [PrintStash](https://github.com/xiao-villamor/PrintStash)'s `APP-MAP.md`.

The glossary format, the three-part test for recording architecture decisions, and `references/writing-for-agents.md` are adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT). `references/writing-style.md` and the "Enforced by" policy table are adapted from pstack in [cursor/plugins](https://github.com/cursor/plugins) (MIT). This project is not affiliated with or endorsed by Matt Pocock, Lauren Tan, or Cursor.

## License

[MIT](LICENSE)
