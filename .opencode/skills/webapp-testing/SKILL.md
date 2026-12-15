---
name: webapp-testing
description: Use when verifying this webpage works after changes, checking for regressions, JS errors, broken interactions, or desktop/tablet/mobile layout issues.
---

# Webapp Testing (haka_project)

Use this skill after modifying `index.html`.

## Quick smoke test (manual)
1. Open `index.html` in browser and hard refresh (`Ctrl+F5`).
2. Confirm page renders (no blank screen).
3. Check browser console for JS errors.

## Core interactions to verify
- 3D scene loads and animates (train moves on track).
- Drag to rotate view; wheel/pinch zoom works.
- Click a 3D station label: camera focuses and info card opens.
- Info card buttons: previous/next/speech/close work.
- Top links open correctly (YouTube / learning site / game).
- Chat widget opens, quick questions respond, input submit works.

## Responsive checks
- Desktop (>=1280px): left sidebar visible, header offset correct, info card on right.
- Tablet (768-1023px): sidebar hidden, bottom station bar visible, no overlap.
- Mobile (390px width): header/buttons wrap/scroll cleanly, bottom bar usable, info card readable.

## Regression checks for this project
- Tunnels/portals appear at green-hill track intersections (no train clipping through hill).
- Trees do not overlap track or key hills.
- Station 1 gate does not block train.

## If page is blank
- Check console error first.
- Run a syntax check on extracted inline script.
- Revert last risky edit and re-apply in smaller steps.
