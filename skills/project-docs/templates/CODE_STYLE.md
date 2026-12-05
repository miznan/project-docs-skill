# Code Style

<!-- Project-specific rules agents and humans follow. Real tools and paths only. Seed from ~/.claude/rules/common/coding-style.md if present. Imperative lines; a prohibition names the alternative. -->

**Language(s):** {…} · **Formatter:** `{cmd}` · **Linter:** `{cmd}` · **Config:** `{paths}`

## Principles

- Simplicity first: smallest change that works; no speculative abstractions.
- Immutability: {language-specific rule, e.g. `final`/`const`, copyWith, spread}.
- Early returns; max 4 nesting levels.
- No dead or commented-out code — delete it.
- Comments only for non-obvious *why*.

## Naming

| Thing | Convention | Example |
|---|---|---|
| Variables / functions | | |
| Types / classes / components | | |
| Files | | |
| Constants | | |
| Booleans | `is`/`has`/`can`/`should` prefix | |

## Structure

- Organize by {feature / layer} — see [ARCHITECTURE](ARCHITECTURE.md#folder-structure).
- Files {200–400} lines typical, {800} max; extract at {600}.
- Functions < 50 lines.

## Imports

<!-- Ordering, absolute vs relative, barrel files allowed or not. -->

## Error handling

<!-- Typed errors, never swallow, user-facing vs logged messages. -->

## State / data flow

<!-- Framework-specific pattern (e.g. Riverpod providers, React hooks, Redux slices) with one canonical example path. -->

## Generated code

<!-- Which files are generated, how to regenerate, never hand-edit. Omit if none. -->

## Strings / i18n

<!-- Where UI strings live; hardcoded text allowed or not. Omit if not applicable. -->

## Git

- Conventional commits: `feat|fix|refactor|docs|test|chore|perf|ci: <description>`
- Branch: {…} · PR rules: {…}

## Open questions

- OQ-1 —
