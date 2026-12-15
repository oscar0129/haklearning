---
name: frontend-design
description: Use when improving the visual design, layout, responsiveness, spacing, typography, color consistency, or UI polish of this Hakka 3D learning webpage.
---

# Frontend Design (haka_project)

Use this skill when editing `index.html` UI/UX.

## Project context
- Single-file project: `index.html` (Tailwind CDN + custom CSS + Three.js + inline JS).
- Main UI areas: top header/actions, left desktop sidebar, mobile station bar, 3D labels, info card, chat widget.
- Language/content: Traditional Chinese (zh-TW), Hakka learning theme.

## Goals
- Keep the Hakka visual identity (indigo/red/amber, oil-painting/tung blossom feel).
- Preserve clarity on desktop, tablet, and mobile.
- Avoid layout regressions (overlaps, clipped text, blocked 3D canvas).

## Checklist
1. Confirm target viewport(s): mobile (390px), tablet (768-1024px), desktop (>=1280px).
2. Prefer Tailwind utility classes already used; keep style consistent.
3. For responsive changes, verify breakpoints (`sm/md/lg/xl`) and fixed-position offsets.
4. Keep interactive elements reachable (z-index, pointer-events, touch targets >= 40px).
5. Do not break existing IDs used by JS (`info-card`, `module-sidebar-list`, `mobile-module-bar`, etc.).
6. After edits, sanity-check for overflow, text truncation, and button wrapping.

## When changing 3D-adjacent UI
- Ensure labels/cards do not cover key controls.
- Keep sidebar/header offsets in sync (`lg:left-*` / `xl:left-*`).
- Test with info card open and chat open.
