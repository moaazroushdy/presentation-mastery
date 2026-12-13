# Explaining Complex Architectures and Systems Simply

## Contents
- The ten-step method
- Layered diagrams
- Journey technique
- Failure-first technique
- Slide patterns
- Common mistakes

## The ten-step method

1. **Start with the job, not the boxes.** One sentence: what must this system achieve?
2. **Follow one object end to end.** One receipt, one request, one user. Journeys beat structures.
3. **Metaphor first, term second.** "The sender drops a letter" then "that is the producer".
4. **Build in layers.** Layer 1 plain flow. Layer 2 real components with names. Layer 3 configuration detail, only for those who need it.
5. **Limit each view to 3 to 5 boxes.** If more, group them or split the slide.
6. **One color per role, used everywhere.**
7. **Label arrows with verbs** (sends, waits, retries). Meaning lives on arrows.
8. **Name the failure.** Walk the happy path, break one thing, show how the design survives. This is where the value is obvious.
9. **One sentence per concept:** analogy + real example + one rule. Example rule: "Same group shares, different group repeats."
10. **Explain why, not only what.** For each part: what goes wrong without it?

## Test

A non-expert should retell the idea in 30 seconds. If not, simplify again: fewer boxes, a simpler metaphor, or one more example.

## Layered diagram plan

- Slide A: the job and the five handovers (plain words).
- Slide B: the real architecture in one picture, walked left to right.
- Slides C...: one concept per slide, each with analogy, example, mini diagram.
- Appendix: topic maps, configuration tables, glossary.

## Journey technique

Pick one unit of work and narrate it: "A batch starts in billing... it is collected... mapped... submitted... answered... customer is notified." After each handover ask "what can fail here?" The audience then understands why each component exists.

## Failure-first technique

For each design choice show: the failure, what happens without the choice, what happens with it. Examples: slow dependency, partial rejection, restart mid-way, duplicate delivery. Three failures are enough.

## Slide patterns that work

- Problem to answer pairs (pain on the left, fix on the right).
- Numbered flow of five steps with one verb each.
- Analogy map: metaphor part, real term, real example (three columns or cards).
- Before and after.
- Comparison table with the same rows for each option and an honest note on where each option wins.
- Layer cake diagram: zoom from overview to detail.

## Common mistakes

- Opening with the full diagram.
- Defining terms before giving the picture.
- Ten components on one slide.
- Using internal names the audience has never heard.
- Showing only the happy path.
- Mixing three metaphors.
- Claiming guarantees you cannot back ("exactly-once everywhere"). State what is actually promised.