# {App name} — Database

<!-- Source of truth is the schema file/migrations — cite their paths. This doc explains intent, relations, and rules the schema can't show. -->

**Engine:** {SQLite / Postgres / …} · **ORM / access:** {…} · **Schema:** `{path}` · **Schema version:** {n} · **Updated:** {YYYY-MM-DD}

## ERD

```mermaid
erDiagram
  USER ||--o{ ITEM : owns
```

## Tables

### `{table}`

{One line: what a row is.}

| Column | Type | Null | Default | Notes |
|---|---|---|---|---|
| id | | no | | PK |

## Relationships and integrity

<!-- FKs, cascade behaviour (DB-level vs manual), uniqueness, soft-delete rules. -->

## Indexes

| Table | Index | Columns | Why |
|---|---|---|---|
| | | | |

## Access rules

<!-- Row-level security / policies, who can read/write what. Omit for local-only single-user DBs. -->

## Migrations

- Location: `{path}`
- How to create:
- How to run:
- Rules: never edit a shipped migration; add a new one.

## Data lifecycle

<!-- Seeding, backup/restore, retention, deletion, files/blobs stored outside the DB (store path or key, not bytes). -->

## Open questions

- OQ-1 —
