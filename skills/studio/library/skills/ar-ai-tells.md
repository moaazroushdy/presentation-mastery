# Egyptian Arabic AI-Tell Blacklist (Scan Every Script & Title)

Reject and rewrite any line matching these synthetic LLM patterns before rendering:

1. **Contrastive crutch ("It's not X, it's Y"):**
   - Banned: `مش مجرد ... بل ...` / `الموضوع مش X، الموضوع Y` / `الفكرة مش في X لكن في Y` / `مش X، لأ ده Y` (use concrete visible action instead of symmetrical slogans).
2. **Rule-of-three padding:**
   - Banned: `بلا X، بلا Y، بلا Z` / `من غير تعب، من غير وقت، من غير مجهود` / three adjectives stacked at the end of a sentence.
3. **Stock explainer openers:**
   - Banned: `هل تساءلت يوماً` / `في عالم اليوم السريع` / `السر الذي لا يخبرك به أحد` / `دعني أخبرك` / `في هذا الفيديو سنتعلم`.
4. **Translated corporate buzzwords:**
   - Banned: `رحلة النجاح`, `تحقيق الأهداف`, `تعزيز الإنتاجية`, `الذكاء العاطفي`, `نقلة نوعية`, `بكل بساطة` (unless spoken naturally in character).
5. **Unverified fake urgency / stats:**
   - Banned: `99% من الناس لا يعرفون` without a verified teardown source. Replace with `[NEED: source]` or cut.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../../bounded-hill-climbing/SKILL.md). Apply them to **Egyptian Arabic AI-Tell Blacklist Scan Every Script & Title** — Egyptian Arabic AI-Tell Blacklist Scan Every Script & Title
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
