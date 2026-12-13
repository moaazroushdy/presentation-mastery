# Spatial Web — Luxury WebGL2 / Three.js (On-Demand Skill)

Load this file only when the task is a spatial/3D web page, shader, or
WebGL scene. Source: AGENTS.md router §3 + SOUL.md (PDCA QC, Unlazy
Depth Tree). Keep `MEMORY.md` free of this detail.

## The 12 Spatial Laws

1. **One clock.** A single `rAF` loop drives everything. No CSS
   transition fights JS animation; no second timer anywhere.
2. **Scale with `--u`.** One unit variable scales the whole scene;
   never hard-code pixel sizes in more than one place.
3. **Colour through `--k`.** Use `color-mix()` on `--k` for tints and
   grades; never duplicate hex values across rules.
4. **Soft seams.** `mask-image` gradients hide every seam; a hard
   edge is a defect, not a style.
5. **Three.js `0.187.0` only.** Use `THREE.Timer`; cap `dpr <= 2`.
   Search before citing any other version or API.
6. **Cache frames.** `rVFC` JPEG frame cache for video-like
   sequences; never re-render a static frame per tick.
7. **Homography in `matrix3d`.** DOM planes map with `matrix3d`;
   verify corners land on the intended pixels.
8. **Arabic word-only masks.** Split Arabic text by **words only**,
   never characters — ligatures must never break.
9. **RTL is first-class.** Layout, masks, and motion read correctly
   in Arabic RTL; test RTL before shipping LTR.
10. **Depth Tree first.** Before building, decompose into a Depth
    Tree and write runnable/auditable checks in `GATES.md`.
11. **Apple-QC.** Never sign "Done" from one screenshot. Verify
    console = 0 errors, mobile `390x844` and desktop `1440x900`,
    full multi-frame motion strips.
12. **Luxury or nothing.** AetherCraft standard: restrained motion,
    deep blacks, one accent; if a layer adds noise, delete it.

## AetherCraft WebGL2 / Three.js

- Renderer: WebGL2, `antialias: true`, `powerPreference:
  "high-performance"`, `setPixelRatio(Math.min(devicePixelRatio, 2))`.
- Animation: `THREE.Timer` inside the single `rAF` clock (Law 1).
- Materials: PBR where the scene earns it; cheap lambert/standard
  where it does not. Grade with `color-mix()` on `--k` (Law 3).
- Text: Arabic via word-only masks (Law 8); Latin fallback stack
  only after the Arabic path is verified.

## Unlazy Depth Tree & GATES.md

- Every build starts as a Depth Tree: root = the experience, leaves
  = verifiable pieces (scene, camera, light, text, motion, sound).
- Every leaf gets a gate in `GATES.md`: a runnable check with a
  pass/fail line (console errors, viewport sizes, RTL ligatures,
  frame strips). No gate, no "done".
- Fix the system, not the output: when a gate fails, fix the skill
  or the builder, then rebuild and re-gate.
