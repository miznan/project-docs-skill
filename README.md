# project-docs — Claude Code skill

A [Claude Code](https://claude.com/claude-code) skill that sets up a full set of project docs for a new or existing project. It reads your codebase first, then asks you only what the code can't answer. Nothing is invented: every unknown becomes a `TBD` with an open question.

```
├── AGENTS.md          # Rules, tech stack & conventions for AI coding agents
├── PRD.md             # Product requirements, user journeys & non-goals
├── ARCHITECTURE.md    # System diagram, stack, decisions, routes & folder structure
├── DATABASE.md        # Schema, ERD, indexes & migrations
├── DESIGN_SYSTEM.md   # UI tokens, colors, typography & component rules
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

The skill installs to `~/.claude/skills/project-docs` (or `$CLAUDE_CONFIG_DIR/skills/project-docs`). Restart Claude Code or run `/clear`, then run `/project-docs` in any project.

Run the install again to update. To uninstall: `rm -rf ~/.claude/skills/project-docs`.

## What it does

1. **Detects the mode.**
   - Existing project: scans manifests, the source tree, schema and migrations, theme files, lint/test/CI config, and existing docs, then plays back what it found so you can correct it.
   - New project: goes straight to questions.
2. **Asks only what the code can't answer.**
   - Open questions (problem, users, journeys, non-goals, success) as one free-form prompt.
   - Fixed choices (stack, DB, auth, design posture, test tools) as multiple-choice rounds. At most ~4 rounds.
3. **Never overwrites.**
   - Missing docs are created from templates.
   - Existing docs only get missing sections, after you approve the change list.
4. **Never invents.**
   - Unknowns become `TBD` plus an `OQ-n` open question.
   - Suggestions are marked `(proposed — confirm)`.
   - Versions come from the lockfile or manifest, not memory.
5. **Asks before skipping.** It confirms before leaving out a doc that doesn't apply, such as `DATABASE.md` for an app with no DB.
6. **Writes in dependency order:** PRD → ARCHITECTURE → DATABASE → DESIGN_SYSTEM → SECURITY → CODE_STYLE → TESTING → REVIEW → README → AGENTS. Later docs link to earlier ones instead of repeating them.
7. **Wires AGENTS.md into Claude Code.** Claude Code reads `CLAUDE.md`, so the skill creates or updates it with an `@AGENTS.md` import.
8. **Finishes with a report:** files created, updated and skipped, plus every open question grouped by doc.

**Refresh mode:** run it again on a documented project. It diffs the docs against the code (versions, tables, folders, commands) and proposes updates.

`REVIEW.md` tunes Claude's code review: what counts as Important, a nit cap, paths to skip, and repo rules to check on every PR. Local `/code-review` (Claude Code v2.1.333+) reads it, and so does the managed [Claude Code Review](https://code.claude.com/docs/en/code-review) GitHub app (Team/Enterprise). The app reads it from the default branch, and only applies nit caps and skips when that branch is protected.

If you keep global rules in `~/.claude/rules/common/` (`security.md`, `coding-style.md`, `testing.md`), the skill seeds `SECURITY.md`, `CODE_STYLE.md` and `TESTING.md` from them, made specific to each project.

## Repo layout

```
skills/project-docs/
├── SKILL.md           # workflow Claude follows
└── templates/         # one skeleton per doc
install.sh             # self-contained installer (generated)
build.sh               # regenerates install.sh from skills/project-docs/
```

To change the skill, edit `skills/project-docs/`, then run `bash build.sh` and commit both.

## Credits

The PRD, architecture, design-system and agent-rules structures are adapted from [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) (MIT). This project is not affiliated with or endorsed by BMad Code, LLC.

## License

[MIT](LICENSE)
