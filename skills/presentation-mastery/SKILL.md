---
name: presentation-mastery
description: Playbook for designing and delivering great presentations, talks, pitches, demos, trainings and technical walkthroughs. Use this skill whenever the user wants to plan, outline, structure, script, improve, rehearse or review a presentation or deck, asks how to open or close a talk, wants hooks, a clear promise, a recap, speaker notes, or Q&A prep, or needs to explain a complex system, architecture, process, data or technical topic simply with metaphors, analogies and stories. Trigger it even if the user only says "slides", "deck", "talk", "pitch", "explain this to my team/manager", or "make it easier to understand", and combine it with the pptx skill when the deliverable is a PowerPoint file.
---

# Presentation Mastery

This skill covers the thinking behind a presentation: audience, message, structure, opening, explanation, metaphors, stories, closing, delivery. It does not build files. When the user wants a .pptx, do the thinking here first, then build with the pptx skill.

Great presentations are not information dumps. They move a specific audience from where they are to a specific outcome, in a way they can follow and remember.

## When invoked: workflow

1. **Pin down the brief (ask at most one question; assume the rest and say so).**
   - Audience: who, how technical, what they already feel about the topic.
   - Outcome: "After this, [who] will [know / feel / decide / do] [what]."
   - Time and setting: minutes, live or pre-read, room or remote, Q&A?
   - Constraints: manager feedback, required sections, language.
2. **Write the outcome sentence and the one-sentence core message.** If either is vague, fix it before anything else.
3. **Choose the shape** (see Structure). Size it to the time: about 1.5 to 2 minutes per slide for a live talk.
4. **Draft slide titles as full sentences**, in order. Read only the titles: they should tell the whole story.
5. **Design the opening** (hook, stakes, promise, roadmap) and **the ending** (recap, ask, memorable line, thanks). Read `references/openers-and-closers.md`.
6. **For anything complex,** apply the simplification method and metaphor rules. Read `references/explain-complex-simply.md` and `references/metaphors-and-stories.md`. For the hardest concepts, also use the fixed explanation order in `references/explain-order-and-misconceptions.md` (Section 8).
   For hooks, re-hooks, peak and ending design, and persuasion, read `references/attention-and-retention.md` (Section 9).
7. **Write speaker notes** for the opening and closing in full, and key bullets for the middle.
8. **Run the checklist** at the bottom and fix failures before delivering.
9. Deliver in the format the user asked for: an outline in chat by default, or a deck via the pptx skill, or notes/script.

If the user brings an existing deck, review it against these rules first and give concrete fixes (what to cut, reorder, rename, simplify), not general praise.

## The core rules

1. **One audience, one outcome.** Everything is judged by whether it moves this audience to this outcome.
2. **One message per slide.** The title states the message as a sentence ("ETA is slow? Receipts wait safely"), not a topic label ("Failure handling").
3. **The audience is the hero.** The speaker is the guide. Frame sections as what the audience can now do, not what the speaker built.
4. **Simple beats complete.** Cut anything that does not serve the outcome. Move detail to an appendix labelled "for Q&A".
5. **Show, do not list.** Each slide needs a visual: flow, picture, comparison, number. Avoid bullet-only slides.
6. **Slides support the speaker, not replace them.** Live talk: under about 20 words per slide. Detail lives in the voice and notes. A pre-read deck can carry more text.
7. **Story first, jargon second.** Say the everyday idea, then give the technical name.
8. **Be honest.** Never invent numbers, quotes or results. Name risks and limits before the audience does. Mark proposals as proposals.
9. **Repeat the important thing.** State the key sentence early, in the middle, and at the end, in different words.
10. **Design for the back of the room.** Big type, high contrast, few colors, lots of space.

## Structure

Default arc for most talks (adapt to length):

1. Hook
2. Stakes: why this matters to them
3. Promise: what they will be able to do
4. Roadmap (once, short)
5. Big idea or metaphor, mapped to the real terms
6. The journey: one example followed end to end
7. The real thing: the architecture or detail, in layers
8. What goes wrong and how it survives (failure cases)
9. Why this option and not the alternatives (honest comparison)
10. Plan, risks, ask
11. Recap, memorable line, thanks, questions

Short talk (5 to 10 min): hook, promise, one idea, one proof, ask. Decision meeting: lead with the decision and the recommendation (answer first), then evidence. Training: promise, concept, example, practice, recap, repeated per module.

Use signposts: "Three things. First... That brings us to...". Return to the roadmap between sections.

## Opening (first 3 minutes)

Order: Hook, Stakes, Promise, Roadmap.

- **Hook (15 to 30 seconds):** a scenario, a question with a wrong obvious answer, a real surprising fact, a short true story, or a before/after contrast.
- **Promise formula:** "In [time], you will be able to [3 testable abilities]." Add the contract: "Story first, jargon second. Interrupt me anytime."
- Do not open with your bio, the agenda, an apology, or definitions.

Full options and examples: `references/openers-and-closers.md`.

## Explaining complex things

Work in layers: start from the job, follow one journey, use the metaphor before the term, show 3 to 5 boxes per view, label arrows with verbs, then break one thing to show why the design exists. Test: can a non-expert retell it in 30 seconds? Details: `references/explain-complex-simply.md`.

## Section 8: Explaining the hardest things, in the right order

Confront the audience's existing wrong belief first (Muller), create demand before supplying the answer (ask, make them predict, then reveal), use a touchable analogy and say where it breaks (Feynman), give motivation before formula (3Blue1Brown), apply cognitive-load rules (Mayer, Sweller: concrete before abstract, one new element per step, worked example before practice, labels on the diagram, cut tempting detail) and tie big numbers to human scale (Sagan, Kurzgesagt). Fixed template for each key concept:

You think X, then the contradiction, then predict, then a concrete example, then a visual mechanism, then the name and definition last, then where the analogy breaks, then "now you can predict Y".

Details and a worked example: `references/explain-order-and-misconceptions.md`.

## Section 9: Capturing and holding attention

Hide the answer, not the question (Loewenstein; curiosity peaks near 50% confidence). Keep 1 to 2 open loops alive and script a re-hook every 2 to 7 minutes. Make one thing different per section (Von Restorff) and design one peak plus one strong ending (Kahneman). Use Duarte's sparkline (what is versus what could be, ending in the new bliss), one Big Idea, one S.T.A.R. moment, audience as hero. Hang the whole talk on one throughline sentence (Anderson). Test key messages with SUCCESs (Heath). Keep slides simple with one idea each (Reynolds) and make every chart mark earn its place (Tufte). For decision audiences, answer first (Minto). Persuade honestly (Cialdini, Hormozi). Do not rely on the Zeigarnik effect; a 2025 analysis did not support it. Openers (Jobs villain and "one more thing", Dicks 5-second moment, Gallo rule of three and 18 minutes) are detailed in the reference.

Details and checklist: `references/attention-and-retention.md`.

## Metaphors and stories

One main metaphor per talk, mapped explicitly (metaphor part, real term, real example), with its limits stated, and reused at the end. Stories follow character, want, obstacle, turn, result, link, in 60 to 90 seconds. Details and a metaphor bank: `references/metaphors-and-stories.md`.

## Ending (last 3 minutes)

Order: Recap, Ask, Memorable line, Close the loop, Thanks, Questions.

- Recap in six lines or fewer that mirror the roadmap and reuse the same words and metaphor.
- One specific ask: what, by when, who owns it, what risk is removed.
- One repeatable sentence.
- Answer the opening hook.
- Thank, invite the hardest question, then stop talking.
- Do not end with "that's all", new information, or a slide of links.

## Q&A

Repeat the question. Answer in 30 seconds or less and check it landed. "I don't know, I will confirm by [day]" is acceptable. Prepare backup slides for the three hardest questions (cost, risk, "why not X?"). Finish on the strongest line, not on the last question.

## Slide design essentials

- Titles 34pt or larger, body 18pt or larger. If text does not fit, cut words.
- One dominant color, one accent, one dark and one light. Same color means the same role everywhere.
- Consistent layouts for the same type of slide. Align to a grid. Generous white space.
- No clip art, no decorative animation. Use animation only to reveal steps.
- Dark background for opening and closing slides, light for content works well.

## Delivery

Rehearse out loud at least twice, especially the first two minutes, transitions and the ending. Pause after the hook, the key sentence and each question. Look at people, not the screen. Ask a question every 5 to 7 minutes to reset attention. If lost, repeat the last key sentence and continue. Script the opening and closing fully; use bullets for the middle. Leave 10% spare time.

## Checklist (run before delivering)

- [ ] Outcome sentence and core message are written and specific
- [ ] Hook, stakes and promise are in the first three slides
- [ ] Every title is a full sentence carrying one message
- [ ] Reading only the titles tells the story
- [ ] One metaphor, mapped once, limits stated, reused at the end
- [ ] Complex part shown in layers, with one journey and one failure case
- [ ] Key concepts follow the fixed order: misconception, contradiction, predict, example, mechanism, name last, analogy limits, new prediction
- [ ] Throughline sentence written; one peak moment, one designed ending, re-hooks every 2 to 7 minutes
- [ ] Comparison with alternatives is fair, and limits are named
- [ ] No invented numbers or claims
- [ ] The ask is specific, with owner, timing and risk reduction
- [ ] Recap, memorable line, thanks
- [ ] Slide count fits the time
- [ ] Notes written for opening and closing
- [ ] Backup slides for hard questions

## Language

Write slides in the audience's presentation language. Reply to the user in the language they write to you in.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **presentation-mastery** — Playbook for designing and delivering great presentations, talks, pitches, demos, trainings and technical walkthroughs. Use this skill whenever the user wants to plan, outline, structure, script, improve, rehearse or rev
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
