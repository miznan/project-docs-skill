---
name: "{App name}"
description: "{one line: what this design system is}"
colors:
  primary: "TBD"
  on-primary: "TBD"
  surface: "TBD"
  on-surface: "TBD"
  error: "TBD"
typography:
  display: { fontFamily: "TBD", fontSize: "TBD", fontWeight: 700, lineHeight: "TBD" }
  body: { fontFamily: "TBD", fontSize: "TBD", fontWeight: 400, lineHeight: "TBD" }
rounded:
  sm: "TBD"
  md: "TBD"
  full: "9999px"
spacing:
  "1": "4px"
  "2": "8px"
  "4": "16px"
components:
  button-primary: { background: "{colors.primary}", text: "{colors.on-primary}", radius: "{rounded.md}" }
---

<!-- Format: YAML tokens (machine-readable) + fixed-order sections below. Omit sections with nothing true to say; keep order.
Posture: pick the lightest — none/ad-hoc · organic growth · component-library delta (Material/shadcn/MUI: record only deltas) · custom brand.
Tokens: raw → semantic (colors.*, spacing.*) → components; components reference tokens via {path.to.token}, never raw hex.
Platform conventions: use { note: 'Material Title Large' } instead of literal values when inheriting.
Never volunteer colors or fonts unless the user or code confirms them — use TBD or (proposed — confirm). -->

# {App name} — Design System

**Posture:** {…} · **Modes:** {light / dark} · **Accessibility target:** {basic legibility / WCAG 2.2 AA} · **Source of truth in code:** `{theme file}`

## Brand & Style

## Colors

<!-- Per color: why it exists, where used, where NOT used. Note contrast pairs. -->

## Typography

<!-- Roles, ramp, font source (bundled/CDN), rules. -->

## Layout & Spacing

<!-- Scale, grid, margins, breakpoints / form factors. -->

## Elevation & Depth

## Shapes

## Components

<!-- Per shared component: anatomy, tokens used, states (default/pressed/disabled/focus/error). -->

## States

<!-- Global empty, loading, error, offline, permission-denied patterns. -->

## Voice & microcopy

<!-- Tone for labels, buttons, errors, empty states, toasts. Localization rules if multi-language. -->

## Do's and Don'ts

- Do
- Don't

## Open questions

- OQ-1 —
