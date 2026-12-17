# SOP Video — فيديو إجراءات وتدريب

> Original consolidated skill written for Moaaz's stack (2026-12-17, Adoption Phase A). Ideas reimplemented in own wording; no code/text copied from sources. Arabic hard veto applies wherever Arabic voice/text appears: garbled pronunciation or broken shaping rejects the piece regardless of score.

**Attribution:** gquthier/autonomous-sop-video (MIT) tutorial-lane idea; kelano86 fake-UI stage (MIT) as merge note.

## When to use
Workflow → narrated tutorial: software steps, checklists, onboarding, support deflection.

## Workflow
1. Script from the real SOP document, step-numbered; every spoken step maps to one visible action and one checklist item. Drift between SOP and video = fail.
2. Capture clean UI at native resolution; zoom to the control being used, highlight ring lands on the spoken word, cursor moves with intent (no wandering).
3. Fake-UI stage allowed only to avoid messy real capture; it must reproduce the real product's controls faithfully and never fabricate features, prices, or results.
4. Chapters per major step + burned/step captions; viewer can land mid-video and still know which step they are on (persistent step indicator).
5. End with the checklist recap and the failure branch: what to do when the step does not work. A happy-path-only SOP is incomplete.
6. Re-verify against the live product before publish; UI changed = re-shoot affected steps, not a disclaimer.

## Gates (non-negotiable)
- No credentials, customer data, or internal URLs visible in any frame; blur is not a substitute for clean capture.
- Arabic narration follows the golden-announcer + pronunciation gates; UI English terms are pronounced as users say them.

## Integration
- Runs inside existing pipelines (studio / explainer / presentation) at the named stage; it adds a lane/gate and lowers no existing rule.
- Verify output with `mp4-qa-checker` where video is produced; record evidence (report/strip/diff) in the project file.
