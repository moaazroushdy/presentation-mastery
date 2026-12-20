---
name: blender-stickman
description: Build real 3D stickman Shorts in Blender (EEVEE + Python bpy / Blender MCP): one reusable capsule-rig kit, 100% procedural textures, headless rendering, then composite HUD text and procedural audio in shorts-studio and verify through motion_qa, gate and score. Use when a code-drawn frame has detached heads, flat backgrounds, sun artifacts, or logic mismatches, or when the user asks for real 3D.
---

# Blender Stickman — Real 3D for Stickman Shorts

Blender (EEVEE + Python `bpy` / Blender MCP) is the fastest way to get real 3D geometry, crisp brushed/stone procedural textures, and zero-artifact lighting in ~20–45 seconds per 14 s video once one reusable kit exists.

## 1. Honest diagnosis of the code-rendered screenshot (observed pixels)

What already looks strong: the 3D faceted gold mound, low-poly brown mesas, brushed earth strokes, micro-pebbles, dark foreground rock, and 3D rounded capsule limbs look genuinely 3D.

What broke in this render:

1. **Detached floating head on Boss (Top Panel):** The white head sphere floats unconnected above a twisted black-and-white torso inside the gold heap.
2. **Square box artifact around the sun (Both Panels):** A faint dark rectangle outlines the white sun disc (caused by clipped blur/alpha bounds).
3. **Action and logic mismatch (`BOSS 6` vs `LEADER 4`):** Both `"BOSS RIDES"` and `"LEADER PULLS"` sit across the workers' ankles while Leader still has **no wheels**, **no rope**, and trails `4 < 6`, with one grey worker facing right behind the cart and three in front.
4. **Screen toast:** `"Media saved"` sits over the top sun from a phone capture.

## 2. Why Blender is fast and easy for stickmen

Do **not** hand-animate or render slow raytraced Cycles frames:

1. **Build ONE reusable `.blend` kit, reuse forever:** One parented Capsule Stickman `Armature` (head/neck parented to chest = **impossible to detach** + 2-Bone Pole-Target IK on knees/elbows = **impossible to bend backward**), one cart, one gold mound, and one desert ground plane.
2. **100% procedural textures (zero UV unwrapping / zero downloads):**
   - **Brushed Desert Sand:** `Wave Texture` (stretched horizontally) + `Noise Texture` (fine sand grit) → `Bump` → `ColorRamp`.
   - **Faceted Gold and Rocks:** `Voronoi Texture (F1)` → `ColorRamp` + `Bump` + `Metallic = 0.85`, `Roughness = 0.22`.
   - **Crisp 3D Stickman + Comic Outline:** `Principled BSDF` + `Layer Weight (Facing)` rim glow + **Inverted-Hull `Solidify` Modifier** (`Flip Normals`, black unlit material) for a clean 3D silhouette outline from *any* angle (`side`, `3/4`, `front`, `back`).
   - **Zero Sun-Box Artifact:** Real `SUN` lamp + World gradient + Blender Compositor **`Glare (FOG_GLOW)`** node.
3. **EEVEE at `16` samples + headless `blender -b -P`:** Renders a 14 s `1080x1920` animation in seconds/minutes (`Persistent Data = True`).
4. **Hybrid with `shorts-studio`:** Render clean 3D characters + backgrounds in Blender → composite crisp RTL Arabic/English HUD text (`Pillow`) + procedural `-14 LUFS` audio (`synth_audio.py`) → verify through `motion_qa.py`, `gate.py`, and `score.py`.

## 3. Full PDCA execution plan (Blender + `shorts-studio`)

| Phase | 5W1H | Concrete action | Done gate |
|---|---|---|---|
| **1. Plan and Rig Kit** | **What:** Build `assets/blender/stickman_kit.blend` once. **Why:** Eliminates detached heads, wrong facing, and re-modeling per video. | Create 1 `Armature` (`Root -> Pelvis -> Spine -> Chest -> Neck -> Head`; `L/R Thigh/Shin/Foot` + `UpperArm/ForeArm/Hand` with 2-Bone IK + Pole Targets). Attach smooth beveled capsule meshes + `Solidify` outline (`thickness -0.012`, `use_flip_normals=True`). | Render 4-angle contact sheet (`front/side/3-4/back`); zero gaps, zero backward knees. |
| **2. Do: Procedural Shaders and Set** | **What:** Create 4 shared procedural materials + 5-layer set. **Why:** Fixes flat backgrounds and sun-box artifacts permanently. | Add procedural `DesertSand` (`Wave+Noise+Bump`), `MesaClay` (`Voronoi+Noise`), `GoldFaceted` (`Voronoi F1` metallic), `WoodGrain`, and `RimStickman` (`Principled + Layer Weight`). Light with 1 warm directional `SUN` + subtle `FOG_GLOW` compositor glare. | EEVEE preview frame shows crisp rim light, directional shadows, faceted gold shimmer, and smooth sky glow. |
| **3. Do: Animate and Composite** | **What:** Drive poses/props via Python (`bpy`) or NLA Action strips. **Why:** Keeps stride locked to ground travel and lets `shorts-studio` verify physics. | Keyframe 2 stacked scenes (`Cam_Top`, `Cam_Bot`), keep Boss seated cleanly parented to cart gold (`Constraint: Child Of`), attach real 3D rope cylinders, add 3 asymmetric-spoke wooden wheels (`8.4 s`), render `1080x960` strips (`EEVEE` 16 samples), then overlay crisp HUD/counters + `synth_audio.py` in `shorts-studio`. | Zero text covering ankles; `"LEADER PULLS"` fires *after* wheels engage and distance passes `BOSS`. |
| **4. Check and Gate** | **What:** Run `shorts-studio` QA + version check. **Why:** Catches Blender 4.x vs 5.x breaks and motion stalls automatically. | Auto-detect `BLENDER_EEVEE_NEXT` vs `BLENDER_EEVEE`, set `media_type='VIDEO'` before `FFMPEG` on Blender 5.0+, then run `motion_qa.py --strip` + `gate.py` + `score.py`. | `gate.py` passes **100%** and `_motion_strip.jpg` shows zero floating limbs or stalls. |

## 4. Copy-paste Blender prompts (production-ready)

### Prompt A — Headless Blender Python (`blender -b -P`) script generator

Paste into Claude/GPT to generate a single runnable `render_boss_vs_leader.py` script compatible with Blender 4.2–5.1.

```text
Write a self-contained headless Blender Python (`bpy`) script (`blender -b -P script.py`) building a 14.0s (30fps, 420 frames, 1080x1920) 2-panel 3D stickman animation ("BOSS" top vs "LEADER" bottom) with zero external assets.

Compatibility Guard (Blender 4.2–5.1):
- Detect render engine dynamically from `bpy.context.scene.render.bl_rna.properties['engine'].enum_items` (`BLENDER_EEVEE_NEXT` or `BLENDER_EEVEE`).
- Set `eevee.taa_render_samples = 16`.
- For sun bloom without square artifacts, use World gradient sky + emission sun sphere + Compositor `Glare` (`FOG_GLOW`, using `scene.compositing_node_group` if Blender 5.0+ else `scene.node_tree`).
- Output PNG sequence (`1080x960` per camera or full `1080x1920` split via `FFMPEG` with `media_type='VIDEO'` set first).

3D Rig & Inverted-Hull Outline (NO detached heads):
- Build a reusable Capsule Stickman Armature (`Pelvis->Spine->Chest->Neck->Head` + `Thigh/Shin/Foot` + `UpperArm/ForeArm/Hand`) with 2-Bone IK + forward knee Pole Targets and `Track To` neck/head parenting so heads never float.
- Apply `RimStickman` material (`Principled BSDF` white/grey + `Layer Weight` rim boost) + `Solidify` inverted-hull outline (`thickness=-0.015`, `use_flip_normals=True`, black `Emission` slot 1).

5-Layer Desert Set & Procedural Shaders:
- Ground: `DesertSand` (`Wave Texture` stretched on X + fine `Noise` micro-gravel `Bump` + `ColorRamp`), zero giant flat dots.
- Backdrop: Layered low-poly mesas (`MesaClay` `Voronoi+Bump`), distant desert fence + cacti, dark foreground corner framing rocks.
- Cart & Gold: Wooden plank cart + `GoldFaceted` low-poly cluster (`Voronoi F1`, `Metallic=0.88`, `Roughness=0.22`) + `3` wooden wheels with asymmetric grain/spokes.

Timeline (0..420 frames):
- Top (`BOSS`): Boss sits parented to cart gold shouting (`0..420`), 3 grey crew pull taut 3D rope dragging wheelless cart slowly (`0->8m`, middle worker kneels briefly at f170–220).
- Bottom (`LEADER`): White Leader + crew pull (`f0–78`, `0->1m`); Leader stops (`f78–126`) with glowing yellow bulb overhead; crew does upright squat (`f126–252`, knees above floor) sliding 3 wheels under cart; all 4 march fast (`f252–420`, `2->13m`) as wheels spin `>= 600 deg` overtaking top cart.
```

### Prompt B — Blender MCP interactive session (Claude Code + Open Blender 5.1)

Paste into Claude Code connected to Blender MCP to inspect, fix, and render cleanly.

```text
You control Blender via MCP. Work on a duplicate `.blend` file. Follow 5 strict checkpoints:
1. Inspect & Art Bible: Read scene objects/collections/scale first. Lock 5-layer amber desert palette, key light (warm sunset `SUN`), and `1080x1920` vertical framing (`Cam_Top`, `Cam_Bot`).
2. Fix Rig Integrity: Verify every stickman uses one shared Armature (`Head` parented to `Neck/Chest`, 2-Bone IK + Pole Targets on knees/elbows) and `Solidify` inverted-hull black outline. Render a 4-angle multi-view sheet (`front/side/3-4/back`) to prove zero floating heads or inverted knees before animating.
3. Upgrade Procedural Materials: Replace flat fills with `DesertSand` (`Wave+Noise+Bump`), `MesaClay` (`Voronoi+Bump`), and `GoldFaceted` (`Voronoi F1` metallic). Replace any alpha sun plane with a World sky gradient + emission sun + Compositor `Glare (FOG_GLOW)` so zero rectangular box appears.
4. Animate & Verify Contacts: Keep 3D pull ropes taut to crew hands (`Child Of` / `Copy Location`), keep wheel-lifting crew in upright squat (`knee_z >= 0.25m`), rotate asymmetric cart wheels smoothly (`>= 180 deg / 3s`), and keep HUD text (`BOSS RIDES`, `LEADER PULLS`) clear of legs/feet.
5. Render Strip & Handoff: Render `16`-sample EEVEE PNG sequence/MP4 + 12-frame contact sheet, inspect visually, then run `moaazroushdy/shorts-studio` `motion_qa.py` + `gate.py` on the final muxed `.mp4`.
```

## 5. Recommendation

Keep **`moaazroushdy/shorts-studio` as the Director + Text/HUD + Procedural Audio + QA Gate** (`spec_check.py`, `motion_qa.py`, `gate.py`, `score.py`), and swap **only the visual layer** to **Blender `EEVEE` headless (`bpy`)**. That combination eliminates the floating-head/sun-box bugs and gives real 3D textures that nobody else on GitHub can match with a mathematical pass/fail gate.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **blender-stickman** — Build real 3D stickman Shorts in Blender EEVEE + Python bpy / Blender MCP: one reusable capsule-rig kit, 100% procedural textures, headless rendering, then composite HUD text and procedural audio in shorts-studio and ver
- **Candidates:** generate diverse text/script candidates differing by angle, wording, structure, rhythm, typography, and call to action; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** clarity 30, audience fit 25, retention/persuasion 20, correctness 15, readability/safe-zone fit 10.
- **Hard gates:** correct Arabic shaping/RTL; selective tashkeel only; no broken glyphs; claims truthful; text inside safe zones.
- **Evidence:** rendered-frame glyph check, read-aloud/transcribe-back where spoken, safe-zone overlay, blind pairwise; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** check words with visuals, voice, timing, and platform overlays together; then run the repo final-whole climb before ship/publish.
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
