# {App name} — App map

<!-- Navigation index: what a user sees or does → the files that implement it, so an agent opens the right file without searching.
Code only: every path must exist — check each with Glob before writing; never list a planned file. No code yet → skip this doc (ask first).
Link, never repeat: stack and paradigm → ARCHITECTURE, endpoint list → ARCHITECTURE Routes / API, tables → DATABASE, tokens and visual rules → DESIGN_SYSTEM, auth rules → SECURITY.
Paths are relative to the repo root unless a table names a narrower base. One row per user task, not per file. Scale to the app: a small app may need only Screens and Feature map. -->

**Updated:** {YYYY-MM-DD} · Related: [ARCHITECTURE](ARCHITECTURE.md) · [PRD](PRD.md) · [DATABASE](DATABASE.md)

Find a screen in Screens or a user action in Feature map, then open its files. {Entry points: app entry file, router file.}

## Screens

<!-- Every route or screen. Mark URL params with {braces}. Omit for apps with no UI (CLI, API) — Feature map covers commands and endpoints. -->

| Route / screen | User task | Route file | Screen / page |
|---|---|---|---|
| | | | |

## Feature map

<!-- One row per user action, grouped under ### headings by PRD journey or domain. Trace one layer per column: UI → handler or endpoint → logic → data. Write — where a layer does not exist. Several files in one cell: space-separated, most important first.
Proves it works: the user-visible end state that shows the action worked (e.g. "status 'Saved' shows and reopened item has both values"). Unknown → TBD plus an OQ-n in Open questions. -->

### {Journey or domain}

| Action | UI | Handler / API | Logic | Data | Proves it works |
|---|---|---|---|---|---|
| {Screen → action} | | | | | |

## Shared components

<!-- Components or widgets used by two or more screens. Visual rules stay in DESIGN_SYSTEM. Omit if none. -->

| Component | File | Used by |
|---|---|---|
| | | |

## State

<!-- Where app state lives (stores, providers, query cache, local storage) and who writes and reads it. Omit if state is local to each screen. -->

| State / store | File | Written by | Read by |
|---|---|---|---|
| | | | |

## Feature dependencies

<!-- Features that break when another changes: shared data, shared state, required order (e.g. onboarding before sync). Omit if none. -->

- {Feature A} → {Feature B}: {what couples them}

## Gotchas

<!-- Traps that make a check pass or fail falsely (e.g. "titles are trimmed on save, assert the rendered title"). Omit if none. -->

-

## Open questions

- OQ-1 —
