---
name: frontend-design
description: Build polished, responsive web pages and UI components with a clear visual design, accessibility and RTL support. Use when the user asks for a website, landing page, UI, "صمّم لي صفحة", or wants an existing page to look better.
---

# Frontend Design

## Before coding
- Ask (or infer) the purpose, the audience, and one or two adjectives for the feel
  (e.g. calm, bold, playful). Pick a direction and commit to it; avoid generic templates.

## Design rules
- **Layout**: mobile-first, CSS grid/flexbox, generous whitespace, max line length ~70ch.
- **Type**: at most 2 font families; a clear scale (e.g. 14/16/20/28/40px).
  Arabic: use a proper Arabic font (e.g. "IBM Plex Sans Arabic", "Noto Kufi Arabic", "Tajawal").
- **Color**: one primary, one accent, neutrals. Text contrast ≥ 4.5:1. Support dark mode
  with `prefers-color-scheme` when it is cheap.
- **RTL**: `<html dir="rtl" lang="ar">`; use logical properties (`margin-inline-start`,
  `padding-inline`, `inset-inline-end`) instead of left/right.
- **States**: hover, focus-visible, active, disabled, loading, empty and error states.

## Accessibility
- Semantic HTML (`header`, `nav`, `main`, `button` - not clickable `div`s).
- Every image has `alt`; every input has a `label`; full keyboard navigation.

## Deliver
- Start with a single self-contained `index.html` unless the project already has a framework.
- Open it in a browser (Playwright screenshot at mobile and desktop widths) and fix
  what looks off before handing it over.
