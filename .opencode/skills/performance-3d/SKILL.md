---
name: performance-3d
description: Use when improving loading speed, frame rate, memory use, or mobile smoothness for this Three.js-based webpage.
---

# Performance 3D (haka_project)

Use this skill when the page feels laggy, hot on mobile, or slow to load.

## Project hotspots
- Three.js scene in `index.html` (single-file).
- Repeated geometry/material creation in loops (trees, rails, sleepers, tunnel walls).
- Shadow map size and pixel ratio.
- Animation loop (`requestAnimationFrame`) updates labels every frame.

## Optimization checklist
1. **Measure first**: check FPS/CPU in browser devtools; test mobile viewport.
2. **Renderer**: cap `devicePixelRatio` (already capped at 2); lower to 1.5 on small screens if needed.
3. **Shadows**: reduce `shadow.mapSize` (e.g. 1024) or disable shadows on low-power/mobile.
4. **Geometry reuse**: reuse geometries/materials for repeated objects (sleepers, trees, pillars).
5. **Object count**: reduce sleeper/rail segment counts if needed (keep visual quality acceptable).
6. **DOM updates**: avoid unnecessary layout work; update labels only when camera/module changes significantly.
7. **Assets/CDN**: keep CDN scripts minimal; consider local bundling only if requested.

## Safe change rules
- Preserve visual meaning (stations, train route, tunnel openings).
- Change one performance lever at a time and verify visuals.
- Re-test desktop + mobile after each change.
