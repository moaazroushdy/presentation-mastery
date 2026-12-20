# Interactive Explainer — Universal Template (On-Demand Skill)

Load this file only when the task is an interactive explainer.
Source: AGENTS.md router §3. Keep `MEMORY.md` free of this detail.

## The contract

- **One self-contained HTML file.** Everything inline; it must open
  and run with no server and no network.
- **`MODEL` separate from renderer.** All facts, numbers, and copy
  live in one `MODEL` object; the renderer only draws what `MODEL`
  says. Never hard-code a fact inside a drawing function.
- **Live SVG visual metaphor.** The best metaphor for the idea,
  drawn as live SVG, animated with an `rAF` token (single clock).

## The 17 lenses (Why → Next Actions)

Cover all 17, in this order. Skip none; a missing lens is a hole
in the explanation.

1. **Why** — why does this matter, in one sentence.
2. **What** — what is it, precisely.
3. **Who** — who is it for, and who is it not for.
4. **When** — when it applies, when it does not.
5. **Where** — where it happens / lives.
6. **How (overview)** — the 3-step shape of it.
7. **How it works** — the mechanism, step by step.
8. **How it fails** — the failure modes, honestly.
9. **What-if** — what-if failure injection: change one input live
   and show what breaks.
10. **Compare** — versus the nearest alternative, side by side.
11. **Numbers** — the quantities that decide it (with units).
12. **Example** — one concrete worked example, end to end.
13. **Analogy** — the one analogy that makes it click.
14. **History** — where it came from, briefly.
15. **Future** — where it is going, and what would change it.
16. **Misconceptions** — the three wrong ideas people hold.
17. **Next Actions** — exactly what to do next, in order.

## Required features

- Depth toggle (overview / deep) and audience toggle (beginner /
  expert) — both re-render from the same `MODEL`.
- What-if failure injection (Lens 9) as a live control, not a
  static paragraph.
- Quiz (3–5 questions) with instant feedback.
- Presenter tools: step-through, highlight, reset.
- Dark/light theme. Full accessibility: keyboard navigation, ARIA
  labels, focus visible, reduced-motion respected.
- Arabic RTL: word-only text splitting (never characters), ligatures
  intact; verify at `390x844` and `1440x900`.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Interactive Explainer — Universal Template On-Demand Skill** — Interactive Explainer — Universal Template On-Demand Skill
- **Candidates:** generate diverse explanation candidates differing by cold open, analogy, example, diagram, sequence, and interaction; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** comprehension 35, retention 25, relevance/benefit 20, visual clarity 10, action/next step 10.
- **Hard gates:** topic + stake + question early; no title/agenda-first opening; facts sourced; Arabic/RTL correct where used.
- **Evidence:** timed outline, diagram contact sheet, comprehension questions, presenter/audience read; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** test the full timed explanation for understanding, fatigue, and final action; then run the repo final-whole climb before ship/publish.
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
