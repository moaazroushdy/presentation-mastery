# Studio — film-making workflow (saved from user's studio.rar)

Saved 2026-12-11 from `~/workspace/user/files/studio.rar` (user upload).
Original also kept at `~/workspace/user/files/studio/`. This copy is the working library.

## What it is

A complete code-rendered Shorts studio, library v1.1.2: 20 skills, a frame
engine (`build/studio.py`), shared props (`build/kit.py`), a mixer
(`build/audio.py`, -14 LUFS), a QA gate (`gate.py`), a scorecard
(`build/score.py`), a plan builder (`build/plan.py`), measured teardowns of
10 source videos, and build scripts `build/film1.py` … `build/film7.py`
plus `build/stick1.py`.

Order of operations (from its README): measure a source → write a plan
(`build/plan.py`) → build the film → gate it (`gate.py`) → score it against
the source (`build/score.py`) → fix the system, not the film.

## Verified state on save (2026-12-11)

- Extracted cleanly with unrar; 1.3 MB, README + NEXT.md + skills + build +
  mindframe + teardowns + profiles.
- Manifest check: **MISMATCH** at first save — manifest digest `b657d42e…` vs disk
  `ab31f6bb…`. Only 3 of 20 skills differ from the manifest:
  `character-design`, `lighting`, `story-and-hook`. The other 17 match.
  The disk library is a slightly newer state than its manifest snapshot.
  (Superseded: after the studioV3 replacement below, manifest check is **OK**,
  digest `33a5b97e…`, 27 files, 21 skills.)
  Before gating a new plan, regenerate the manifest (`cd skills &&
  python3 build_manifest.py`) and the rules (`python3 build_rules.py`) so
  `build/plan.py` does not refuse on a stale hash — or use the existing
  plans, which were written against this library state.
- `build/film7.py` is the faithful replica of
  `https://www.youtube.com/watch?v=jpj3u8o8pv0` ("Overthinker vs Doer:
  Same Stone", STICK TO IT, 25 s, 13.9M views): 25.0 s, 30 fps, 0 hard
  cuts, stacked DOER/OVERTHINKER panels, shared DAY 1→100 counter,
  payoff label swap at 20.0 s, end card at 24.0 s. Render:
  `python3 build/film7.py --lang ar` (Arabic release, `out/film7.mp4`).
  Plan: `build/plans/film7.plan.json` (source jpj3u8o8pv0, 13,911,048 views).

## Known gap: audio library is NOT in the archive

`film7.py` needs `audio/music/bgm-getting-it-done.mp3` plus Kenney SFX
(footsteps, clicks, impacts) from an audio library that was left out on
purpose (251 MB, licensed separately). `build/audio.py` looks for it via
`STUDIO_AUDIO_LIB` env, `<studio>/audio-library`, `<studio>/starter-pack`,
`/downloads/studio/audio-library`, or the stickman repo path — none exist
here. When rendering, either point `STUDIO_AUDIO_LIB` at a local library
or generate original substitute bed/SFX and place them at the paths
`film7.py` expects. Do NOT copy the original video's music
("FUNK UNIVERSO (Super Slowed)" by Irokz) — use an original bed.

## Standing instruction from the user (2026-12-11)

Use this studio workflow for ANY stickman video the user asks for. It is
the standing tool for all stickman video requests — do not fall back to
ad-hoc code builds when the studio covers the video.

## How to use

- Read `library/README.md` first, then `library/skills/studio-standard/SKILL.md`
  and `library/skills/story-and-hook/SKILL.md`.
- Render a film from `library/build/`; gate it; inspect frames before
  delivering; report what is legible/verified and what is not.
- The studio's own standing note (NEXT.md) says "only what he asks for,
  no new films on spec" — build only what the user asked for.

## studioV3 replacement (2026-12-11, user upload `~/workspace/user/files/studioV3/`)

Replaced the working library with the studioV3 archive (106 files). The
pre-studioV3 green library is backed up at
`~/workspace/custom-skills/studio/library-pre-studioV3-backup/` (the v1.1.2
backup is `library-v1.1.2-backup/`). README still labels the library 1.1.2;
the new system is identified by `gate_rules.src.json` version `2026-12-11.1`.

New system (see `library/AGENT_PLAYBOOK.md`, 7 stages in strict order):
deconstruct source → lock plan → author spec JSON (`build/specs/<film>.spec.json`)
→ pre-render gate (`build/spec_check.py --spec … --profile … --script …`, MUST
PASS; film7 enforces it in `__main__`) → render → motion & strip QA
(`build/motion_qa.py --strip`) → gate (`gate.py`) + score (`build/score.py`).
New tools: `build/deconstruct.py` (reference → calibrated profile + spec
scaffold), `build/spec_check.py` (spec + Details Law + profile parity +
counter/diagram sync + rolling props + verdict + AST audit of the build
script's Canvas/studio kwargs), `build/fidelity.py` (texture/landmark audit,
restored from backup), `build/qc_3d.py` (3D product gate, restored).
New gate rules: `gate.min_roll_deg_per_3s` 45°, `gate.max_panel_still_s` 2.0s,
`gate.min_source_motion_ratio` 0.5; source-calibrated comparison-motion check.
New motion_qa laws: knee floor 22px, contact pin drift 14px, total roll ≥360°
AND ≥45° in EVERY 3s sliding window, MP4 90° rotational asymmetry, per-panel
anti-stall ≥2.0s. Restored from backup (archive lacks them): `audio-library/`
(synthesized bed/SFX), `skills/product-3d-modeling/`, the 3 `gate.3d_*` rules
(26 gate thresholds total), `build/fidelity.py`. Re-applied V3 fixes the archive
lacked: score.py counter regex (`D\s*A\s*Y`), studio-standard §11 (Zero-Dead-Air
& Relative Benchmark Law, CLI adapted to `--spec`), character-design §8
(anti-kneeling brace, numbers adapted to 22px knee floor), scene-description
`[spec]` lesson. Archive's `movement-and-animation` §15 and `lighting` kept
as-is (newer); its §16 not carried (contradicts the scroll-coupled design).

**First-try verdict: FAIL — 4 defects had to be fixed before green.**
(1) `spec_check` refused the shipped spec at the 19.6s carrier hand-off
(`top`, 19.5s): the check demanded ONE carrier span t+0.20s, so two contiguous
carriers (ground scroll ends 19.6s, free-roll starts 19.6s) looked like a gap.
Fixed the checker to union coverage sampled every 0.05s; the film's motion
there is continuous. (2) Render crashed at t≈8.78s: PIL `rounded_rectangle`
inverts its internal bars when a box side is < 2·radius+2 — the growing bar
chart (r=1) and later the idea-bulb base (r=3, t≈20.27s) pass through that
size. Fixed in `studio.py` `rect()` by clamping the radius to fit the box
(zero visual change to non-crashing rects). (3) `motion_qa` crashed with
`AttributeError: 'tuple' object has no attribute 'get'` — the asymmetry check
called `.get` on `(t, prop)` tuples; fixed the comprehension to unpack them.
(4) Score NOT CLEAN (80 "??" overlaps): the archive draws "??"/"!!" via
`c.text`; re-applied V3 fix #4 (hand strokes). Then motion_qa flagged doer
contact-pin drift 14.4px at t=9.6s (limit 14px): re-applied V3 fix #6 (front
hand pins to the stone surface on the shoulder→centre line). Then gate refused
18/19 on first motion 1.77s (limit 0.5s): re-applied V3 fix #2 (200px/s shove
burst, τ=0.25s, + 20° rock at 3Hz decaying over 0.45s) — the opening reads as
a hard shove for ~0.5s, stronger than the original's gentle start.

Verified green after those fixes (2026-12-11 15:03–15:15 EET):
- `build_rules`: **138 rules** (26 gate thresholds, 112 lessons, 21 skills),
  content sha `5877cbeb…`; manifest **OK**, 27 files, digest `33a5b97e…`.
- `spec_check`: **PASS 20/20**. Plan regenerated (9 rules cited, v2026-12-11.1).
- film7 EN: gate **19/19**, score **15/15 CLEAN**, motion_qa **0 defects**,
  first motion 0.0s, longest still 2.67s at 21.2s, motion energy 1.305 (1.32×
  source 0.986), counter 100/100, 0 overlaps, loudness -13.9 LUFS.
  Total stone rotation **1823.1°** (spec 1400°); 3s windows 324°/411°/499°/
  388°/101°/116°/108° (floor 45°). `library/out/film7_en.mp4` (5.0 MB).
- film7 AR: gate **19/19**, score **15/15 CLEAN**, motion_qa **0 defects**,
  first motion 0.0s, motion energy 1.325. `library/out/film7.mp4` (5.0 MB).
- Both motion strips read by eye: stone rounds square→sphere with moving
  crack/facet, board reaches 16 stages at Day 100 / 20.0s, overthinker points
  at the board 20–24s with "?", sphere rolls on through the verdict, end
  cards clean ("FOLLOW FOR MORE" / "تابع للمزيد"), Arabic correct.
- Delivered films in `~/workspace/your_files/overthinker-vs-doer-v3/` were NOT
  overwritten; verification renders live in `library/out/`.

## AI-Shorts upgrade (2026-12-11 17:15 EET)
Studied Anil-matcha/AI-Youtube-Shorts-Generator (6,778 stars, MIT; local clone in
`~/workspace/research/ai-youtube-shorts-generator/`). Added 2 skills —
`highlight-mining` (long-form → ranked Shorts candidates, 8-signal virality
framework as HYPOTHESES, never gate input) and `auto-reframe` (face-tracked 9:16
reframe for real footage only) — plus 18 lessons (`ai-shorts-gen` source) across
8 skills. Rules: **156** (26 thresholds, 130 lessons, 23 skills), content sha
`f09cd22a`; manifest OK, 29 files, digest `ceaf0540bb33`. Deliberately NOT
adopted: clipping real footage as the product, the 45-90s sweet spot (contradicts
measured 25-50s films), LLM scores as evidence, MuAPI dependency, Haar as written.
Full study: `~/workspace/studio-upgrade-ai-shorts/UPGRADE.md`.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Studio — film-making workflow saved from user's studio.rar** — Studio — film-making workflow saved from user's studio.rar
- **Candidates:** generate diverse art/visual candidates differing by silhouette, composition, palette, lighting, camera, pose, and motion language; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** beauty/appeal 25, story clarity 25, character consistency 20, motion readability 15, production feasibility 15.
- **Hard gates:** no crude placeholder as final; character/style locks preserved; anatomy/hands/text checked; safe zones respected.
- **Evidence:** contact sheet, character/style lock comparison, motion strip, mobile-size review, blind pairwise; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** judge art inside the timed sequence with voice, captions, and platform UI; then run the repo final-whole climb before ship/publish.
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
