# Security

<!-- Project-specific. Keep only rules that apply to this stack. Seed from ~/.claude/rules/common/security.md if present. -->

**Updated:** {YYYY-MM-DD}

## Reporting a vulnerability

<!-- GitHub shows this file as the repo security policy. Keep this section. -->

Report privately to {email or GitHub private vulnerability reporting link}. Do not open a public issue. Expect a reply within {n} days.

## Threat surface

<!-- What an attacker can reach: network endpoints, deep links, file imports, IPC, third-party SDKs, stored data on device/server. -->

| Surface | Exposure | Mitigation |
|---|---|---|
| | | |

## Data handled

| Data | Where stored | Leaves device/server? | Sensitivity |
|---|---|---|---|
| | | | |

<!-- Store / privacy declarations (Play Data Safety, App Store privacy labels, GDPR) that must not regress. -->

## Secrets

- Never commit secrets. Use {env vars / secret manager / CI secrets}.
- Required secrets: {list names only, never values} — documented in [README](README.md#environment-variables).
- Rotate any secret that touched git history or logs.

## Authentication and authorization

<!-- Method, session/token lifetime, where authz is enforced (server/RLS, never client-only). Omit if no auth. -->

## Input validation

- Validate all input at system boundaries ({forms, API, file import, deep links}) with {library/approach}.
- Parameterized queries only — never string-built SQL.
- Escape/sanitize anything rendered as HTML.

## Dependencies

- Audit command: `{npm audit / flutter pub outdated / pip-audit / …}`
- Policy: {…}

## Pre-merge checklist

- [ ] No secrets in diff
- [ ] New input paths validated
- [ ] New network calls / SDKs declared in [ARCHITECTURE](ARCHITECTURE.md#external-services) and privacy declarations
- [ ] Error messages leak no internals

## Open questions

- OQ-1 —
