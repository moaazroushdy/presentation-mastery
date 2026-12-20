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

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Spatial Web — Luxury WebGL2 / Three.js On-Demand Skill** — Spatial Web — Luxury WebGL2 / Three.js On-Demand Skill
- **Candidates:** generate diverse design candidates differing by concept, hierarchy, layout, type/colour, density, component states, and motion; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** task comprehension 25, hierarchy 20, usability 20, trust/action 15, aesthetics/signature 10, RTL/accessibility 10.
- **Hard gates:** console clean; no overflow; contrast/focus/targets pass; all states designed; Arabic/RTL intact.
- **Evidence:** same-content mobile/desktop screenshots, task flow, deterministic checks, blind pairwise finalists; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the whole flow in the real browser/device sizes, including empty/error/loading states; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
- **Viral Front Gate:** before production, this skill inherits Stage 0 seed/persona, demand, one promise, packaging/opening, retention, share/save, emotion, and score/gate; no script/render before pass or logged owner override.

<!-- incomplete-list-open-loop:v1 -->
## Incomplete-List Open Loop (owner order 2026-12-19)
Where a list/table/checklist genuinely fits, consider the empty-table
retention pattern (`skills/incomplete-list-open-loop/SKILL.md`): Frame 0
shows a titled incomplete table/list/scale with named rows, muted-readable
(topic + stakes + open question in 2s, presentation-opening and
process-first compatible); rows fill one by one on beats, strongest/verdict
row last, completed table held at the end. Adaptation here: question table resolved across the talk; never agenda-first.
Declare row count + fill times in the brief/plan; every promised row paid
off, no fake/padded rows, safe-zone/168px readability, SFX or deliberate
silence per row fill. Bounded hill-climb tournament on list title, row
order, fill timing; measure stayed/VVSA, APV/completion, rewatch, share/save
vs comparable work, one variable per test. Evidence: Logan Forsyth breakdown
(8.3M -> 43.9M creator-reported repost example, not controlled proof).

<!-- hook-taxonomy-mandatory:v1 -->
## Hooks Mandatory (owner order 2026-12-20)
Every video/output here MUST pass the hook gate
(`skills/hook-taxonomy-mandatory/SKILL.md`, 36 hook types:
anticipation, fake-out, danger, curiosity gap, incomplete list,
process-first, before/after, impossible number, villain, confession,
wrong-answer, countdown, comparison, shock, question, pattern
interrupt, audio/text hooks, and more). No script/render without
declared hook: types, source scene, Frame 0, 0-4 word text, first
line, first sound, open question, stakes, partial/full payoff times.
STORY LAW: open at the MOST EXCITING scene (cold open / in medias
res), withhold its outcome, then rewind/continue and return to that
scene for payoff; never setup/greeting/logo/title/definition first.
Muted 2s: topic+stakes+question. Hill-climb 5-8 hook TYPES -> beam 3
-> blind pairwise; partial payoff ~25%, re-hook 40-60%, full payoff +
callback. Adaptation here: دخلة جامدة cold open: incident/number/villain/wrong-answer, never title/agenda. Truth/Arabic veto;
measure VVSA/stayed + APV/completion, predicted vs realised logged.
Evidence: Sam Foundation reel anticipation/fake-out/danger (creator
claim, lead-magnet engagement, not proof); no hook guarantees virality.
