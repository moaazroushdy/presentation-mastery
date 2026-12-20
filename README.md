# It's 2 AM. The system is down. Your deck starts with an agenda.

Thousands of receipts keep arriving. The room is watching you.
Your first slide says "Agenda." You have already lost them.

**This repo exists so that never happens again.**

> **Big Idea:** Presentations fail at the opening, not the content — so every talk here is written like a story, explained like a journey, and rendered like a living system.

You probably think a great presentation is complete information, neatly listed.
Wrong. Completeness is what puts rooms to sleep.
Great presentations move one audience to one outcome — and they are *engineered*, not improvised.

---

## What is → What could be

**What is:** title slide, agenda, bullet walls, definitions before pictures.
The audience nods, retains nothing, decides nothing.

**What could be:** a cold-open hook in 30 seconds. One metaphor carrying the whole talk.
A failure you can trigger live. A closing line they repeat to their manager tomorrow.

This collection is the bridge: **presentation skills + animation skills**, written for AI agents and the humans who direct them.

---

## Three skills run every talk. The rest make it move.

| Skill | What it does | Reach for it when |
|---|---|---|
| [`legendary-presentations`](skills/legendary-presentations/SKILL.md) | Writes the talk: دخلة جامدة cold open, Duarte sparkline, SUCCESs, explain-the-complex ordering, attention capture, Egyptian-Arabic speaker script, data storytelling, Arabic/RTL + accessibility + remote, 15 QC gates | Any presentation, pitch, or technical talk — **always first** |
| [`interactive-presentation`](skills/interactive-presentation/SKILL.md) | Renders it as one self-contained HTML keynote: dual theme, animated token on SVG wires, click-to-inspect modals, chaos controls, presenter studio | Architecture, systems, concepts — instead of static slides |
| [`presentation-mastery`](skills/presentation-mastery/SKILL.md) | The original playbook: outcome sentence, hook table, promise formula, ten-step simplification, metaphor bank, explanation order + misconceptions, attention + retention, closing + Q&A protocol | Planning, reviewing, or rehearsing any talk or deck |
| [`explainer`](skills/explainer/SKILL.md) | One self-contained HTML explainer, 17 lenses from Why to Next Actions | Teaching one concept deeply |
| [`spatial-web`](skills/spatial-web/SKILL.md) | Luxury WebGL2 / Three.js spatial pages, Arabic RTL done right | Immersive web experiences |
| [`studio`](skills/studio/SKILL.md) | Stickman Shorts film studio: 20+ library skills (story, cinematography, movement, virality, QA gate) | Animated short-form video |
| [`blender-stickman`](skills/blender-stickman/SKILL.md) | Real 3D stickman in Blender: capsule rig, IK, procedural shaders | 3D character shorts |
| [`2d-documentory-skill`](skills/2d-documentory-skill/SKILL.md) | 16:9 stick-figure documentary engine: titles → script → voice → beats → render | Documentary explainers |
| [`viral-thumbnails`](skills/viral-thumbnails/SKILL.md) | Packaging-first thumbnails: hook, safe zones, stamp tests, 7/7 audit | Shorts + long-form covers |
| [`find-skills`](skills/find-skills/SKILL.md) | The pipeline gate: local skills → skills.sh → verify → adopt or create | **Every request, before any work** |

---

## The S.T.A.R. moment: kill the broker, live

Mid-talk, the presenter clicks **Kill Broker 1**.
Leader election animates. ISR shrinks 3 → 2. Receipts keep flowing.
No slide can do that. A living diagram can.

That is the standard here: if it can move, it moves; if it can break, you break it on purpose, in front of the room, and show the recovery.

---

## No ad-hoc work. Ever.

Every request passes the [`find-skills`](skills/find-skills/SKILL.md) gate first:

1. **Local skills first** — this repo, your router, your catalog.
2. **skills.sh leaderboard** — battle-tested before novel.
3. **`npx skills find`** — search the open ecosystem.
4. **Verify quality** — installs, source, stars, and read the content.
5. **Adopt with approval** — save it, route it, name it.
6. **Nothing found? Create the skill**, save it, then execute through it.

Name the skill. Execute through it. Verify before "done."

---

## Quick start

```bash
git clone https://github.com/moaazroushdy/presentation-mastery.git
```

Point your agent at a skill and give it a job:

```text
Read skills/legendary-presentations/SKILL.md, then write my Kafka talk:
audience = engineering managers, outcome = approve the pilot, 30 minutes.
Then render it with skills/interactive-presentation/SKILL.md.
```

The agent writes the story first — hook, sparkline, headlines, script —
passes the QC gates, and only then builds the HTML keynote.

---

## How a talk is built here

1. **Outcome sentence.** "After this, [who] will [decide/do] [what]."
2. **Cold open.** Scenario, wrong-answer question, or impossible number. Pause two seconds.
3. **Promise.** "In 30 minutes, you will be able to explain, read, and decide."
4. **One metaphor, mapped.** Post office → producer, topic, partition, offset. Limits stated.
5. **One journey, end to end.** Follow one receipt. At each handover: what can fail here?
6. **Failure-first.** Break it live. Show survival. That is where value becomes obvious.
7. **Honest alternatives.** Steelman the rival. Concede where it wins.
8. **Recap, ask, memorable line.** "Publish once. Rescue only the rejected. Lose nothing."

---

## Repository structure

```text
skills/
  legendary-presentations/   # writing & story (the merged master skill)
  interactive-presentation/  # HTML keynote renderer
  presentation-mastery/      # original playbook + references/
  explainer/  spatial-web/   # interactive explanation & 3D web
  studio/                    # stickman film studio + library/skills/
  blender-stickman/          # Blender 3D character work
  2d-documentory-skill/      # documentary engine
  viral-thumbnails/          # packaging & covers
  find-skills/               # the pipeline gate
```

Studio ships as `SKILL.md` + `library/skills/` playbooks.
Renders, backups, and media stay out — skills are text, and text travels.

---

## Add a skill

1. Create `skills/<name>/SKILL.md` — one job, clear triggers, hard rules.
2. Attribute every borrowed framework to its author.
3. No secrets, no personal data, no invented numbers. Ever.
4. Route it: say when it runs and what it hands off to.

---

## The close

You came for slides. Leave with a system:
**hook them in 30 seconds, carry them on one metaphor, break it live, close on a line they repeat.**

Publish once. Rescue only the rejected. Lose nothing.

[النسخة العربية](README_AR.md) · MIT License

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill Climbing — every stage + final whole

Core: [skills/bounded-hill-climbing/SKILL.md](skills/bounded-hill-climbing/SKILL.md). This repo uses bounded
candidate tournaments at every meaningful stage and again on the final whole:
diverse candidates → frozen objective + hard gates → cheap screening → diverse
beam/Pareto → one-lever refinement → keep only measured improvement above noise →
ledger → final-whole climb. Micro budget = 3 candidates/beam 2/1+1 rounds.
Standard = 5–8 screened to beam 3, max 2 refinement rounds/stage + max 3 final
rounds. Deep only by explicit owner order. Stop on target, 2 no-keep rounds,
marginal gain/noise, evaluator disagreement, or cap — never very long loops.

- **Domain:** presentation
- **Stage map:** audience outcome → cold open → story arc → analogy/example → diagram/visual → speaker script → final comprehension whole
- **Every existing skill** carries a skill-specific Bounded Hill-Climb Contract.
- **Ledger:** `docs/hill-climb-ledger.md`.

**Stage 0 Viral Front Gate is mandatory before script/render:** seed viewer/persona,
demand evidence, one promise, packaging candidates, presentation/process opening,
hook, retention architecture, share/save/comment triggers, emotion arc, and
calibrated score/gate. No production before pass or logged owner override.

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.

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

## Motion-Graphics Style Clone (owner order 2026-12-19)

Reference-video style extraction lives at `skills/motion-graphics-style-clone/SKILL.md` (forensic Phase 1 -> reusable style package Phase 2 -> validation Phase 3). Pipeline rule: when the owner sends a reference video and asks for its style (انسخ الستايل / اعمل زي الفيديو ده), run this skill first — measure HEX palette, type %H, motion ms+easing/stagger/overshoot, scene table, parameterized templates — then produce inside this repo's pipeline. Viral Stage 0, bounded hill-climbing tournaments, proof frame, captions-artistry, Arabic RTL words-only, SFX per transition. Style only; never copyrighted characters/logos/music.

## Abdo Builds Things skills in this pipeline (owner order 2026-12-19)

Extracted by studying the Abdo Builds Things channel; canonical source: https://github.com/moaazroushdy/abdo-builds-things-skills (money figures there are the creator's claims pre-expenses, never profit promises). Invoke each skill at its pipeline stage, not as parked files:

- `skills/abdo-builds-things/design-system-from-reference/SKILL.md` — style-lock/proof-frame stage: one reference image -> measured design system for every screen/scene.
- `skills/abdo-builds-things/agent-qc-before-delivery/SKILL.md` — pre-delivery gate: contact sheet, reference comparison, invented-items file before owner sees output.
- `skills/abdo-builds-things/guides-lead-magnet/SKILL.md` — publish/distribution stage: every video/experiment becomes a tools page + calculator that captures leads.
- `skills/abdo-builds-things/shorts-proof-of-work/SKILL.md` — publish cadence: proof-of-work Shorts that sell the long video and clients.
- `skills/abdo-builds-things/code-cartoon-channel/SKILL.md` — idea/script stage: measured style + approved start frame + voice-first before any animation/render.
- `skills/abdo-builds-things/content-money-math/SKILL.md` — Stage 0 greenlight: RPM/break-even after subscription+time before producing content.

Hard gates stay: approved start/proof frame before render, agent QC before delivery, break-even math before production spend, no invented numbers.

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
