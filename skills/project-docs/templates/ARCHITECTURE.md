# {App name} — Architecture

<!-- Terse build substrate scaled to stakes. Fix only what two features built independently could get incompatibly wrong. Brownfield: ratify live conventions from code. Versions from manifest/lockfile. -->

**Updated:** {YYYY-MM-DD} · Related: [PRD](PRD.md) · [DATABASE](DATABASE.md) · [DESIGN_SYSTEM](DESIGN_SYSTEM.md) · [APP_MAP](APP_MAP.md)

## Overview

<!-- 3–4 sentences: what runs where, paradigm (e.g. layered, feature-first, MVC, serverless, offline-first). -->

## System diagram

```mermaid
flowchart LR
  User --> App
  App --> DB[(Database)]
```

## Boundaries and dependency direction

<!-- Layers/modules, who may import whom, who owns each core entity, where auth/state/side effects live. -->

| Layer / module | Owns | May depend on |
|---|---|---|
| | | |

## Stack

| Concern | Choice | Version |
|---|---|---|
| Language | | |
| Framework | | |
| State | | |
| Data | | |
| Hosting / distribution | | |

## Decisions

<!-- Record an AD-n only when all three hold (test adapted from mattpocock/skills, MIT): (1) hard to reverse, (2) surprising to a future reader without context, (3) the result of a real trade-off between genuine alternatives. Fails any one → leave it out.
When the code moves on: write a new AD-n, list the old approach under its Why ("we did X, dropped it because Y"), and mark the old AD-n superseded by the new one. Keep IDs stable; never renumber. -->

### AD-1 — {decision}

- **Rule:**
- **Prevents:**
- **Why:**

## Conventions

| Concern | Convention |
|---|---|
| IDs | |
| Dates / time zones | |
| Errors | |
| Config / env | |
| Logging | |

## Folder structure

```
{tree, 2–3 levels, with one-line purpose per folder}
```

## Routes / API

<!-- HTTP endpoints, plus screens/routes only when APP_MAP.md is skipped (APP_MAP owns screen → file paths). Payload detail lives in code or an OpenAPI file — link it. Omit if none. -->

| Route / endpoint | Method | Purpose | Auth |
|---|---|---|---|
| | | | |

## External services

<!-- Every third-party API, SDK, or network call; what data crosses. Omit if none. -->

| Service | Purpose | Data sent |
|---|---|---|
| | | |

## Operations

<!-- Environments, build/release, backups, monitoring, cost caps. Only what applies. -->

## Deferred decisions

<!-- Decision — trigger to revisit. -->

## Open questions

- OQ-1 —
