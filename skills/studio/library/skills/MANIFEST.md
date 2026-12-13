# Skills library - one library, one standard

Version: 1.1.2
Changelog: `/downloads/studio/skills/CHANGELOG.md`

Path: `/downloads/studio/skills/<name>/SKILL.md`. This is the only copy of the skills on this machine.
Every lesson inside carries its source video id and view count. A rule with no source is not a rule.

Manifest generated 2026-12-11 17:29 EET. Version: 1.1.2.

**Library digest: `78f03c52bf63acec7e441d6802e74c11d0e3d54d76b277c7eee36ac1364a3454`**

Digest = sha256 over the sorted `<path> <sha256>` lines of the 31 files below. It changes whenever any file in the library changes. A gate verdict that cites a different digest was gated on a different library.

Every file in every skill directory is hashed, helper scripts included (`qa-gate/check.py` and anything beside it). Compiled artifacts (`__pycache__/`, `*.pyc`) are skipped.

## Skills (25)

| skill | files | lines | skill sha256 | last changed | what it covers |
| --- | --- | --- | --- | --- | --- |
| agent-design | 1 | 78 | `f5bf1fb86dea` | 2026-12-10 21:14 | Design the production crew as agents: who owns what artifact, in what order, with what input and output format, and how the work is checked between st |
| auto-reframe | 1 | 47 | `90452efef226` | 2026-12-11 17:16 | Reframe real footage to 9:16 by tracking the largest face with a smoothed window. Real footage only — code-rendered films are already 9:16 and never p |
| character-design | 1 | 54 | `81638377e563` | 2026-12-11 16:55 | Draw a cast that reads at phone size and acts with its whole body: proportions, silhouette, faces, expression range, one drawing family. Load it befor |
| cinematography | 1 | 77 | `7fc9e0670df5` | 2026-12-11 15:02 | Decide where the camera stands, what it sees and how it moves, for every shot of a 2D or code-rendered film. Load it when writing a shot list or when  |
| colour-and-grade | 1 | 70 | `c84e5e90a930` | 2026-12-10 21:45 | Choose the palette, assign meaning to each colour, and grade the film so it reads on a phone. Load it at the start of any film, when a frame looks mud |
| competitor-stack | 1 | 66 | `c74a64b97f1e` | 2026-12-11 17:29 | The best-of stack from the heavily starred GitHub repos (verified 2026-12-11) — what to adopt, adapt, and reject — and how each piece plugs into this  |
| costume-and-wardrobe | 1 | 54 | `5f678435e351` | 2026-12-10 21:14 | Decide what each character wears and what it says before they speak, for stickman, icon or drawn casts. Load it when a film has recurring characters,  |
| creative-script | 1 | 65 | `fed19a68e356` | 2026-12-11 15:02 | Idea generation and line writing. Every film starts from a named, proven video with its view count and reuses that video's idea structure - the same t |
| drawing-and-colour | 1 | 94 | `0a36a009bbcb` | 2026-12-10 21:45 | Draw the frame itself, before any grade: the layer stack, the single ground band, the cast's colour budget, the staging sizes that survive a muted pho |
| edit-and-rhythm | 1 | 119 | `b1b154c52390` | 2026-12-11 17:16 | Assemble the cut: where cuts land, how long shots hold, what transitions mean, and how the film breathes. Load it when joining shots, when a film feel |
| highlight-mining | 1 | 94 | `c17aa3b97d71` | 2026-12-11 17:16 | Mine a long-form video for Shorts candidates. Transcribe it, classify its content type, rank highlights through an eight-signal virality framework, de |
| lighting | 1 | 56 | `7dd7198cb495` | 2026-12-11 16:43 | Decide what is lit, from where, and how much, in every shot of a code-rendered or drawn film. Load it when a frame looks flat, muddy, or when the subj |
| marketing-and-distribution | 1 | 31 | `a809d1ce5b53` | 2026-12-11 17:29 | Title, thumbnail frame, description, hashtags, channel handle and posting packaging for a short. Load it after the film is cut and before anything is  |
| movement-and-animation | 1 | 146 | `52edaeb406f2` | 2026-12-11 16:47 | Make motion believable and correct: pose to pose, contacts, weight, easing, anticipation, follow-through, and how a body moves when it is tired, heavy |
| product-3d-modeling | 1 | 142 | `58f235915b25` | 2026-12-11 15:54 | Enterprise 3D product modeling for supplement packaging and rotationally symmetric products: measurement-first, engine selection (CAD lathe vs TRELLIS |
| production-design | 1 | 52 | `c8ac425d6653` | 2026-12-11 17:16 | Build the world of the film: the set, the props, the scale, the layout and where the eye lands. Load it after the script and before the shot list, and |
| qa-gate | 2 | 71 | `f6fe0191b655` | 2026-12-11 17:16 | The last gate before a film goes to the client. Load it before every delivery and after any change to a film. It runs the measured checks on the encod |
| render-pipeline | 1 | 94 | `da0db949324a` | 2026-12-10 21:14 | Build the film file: deterministic frames from a single timeline, Arabic-correct captions, audio mux, encode and delivery specs. Load it when writing  |
| scene-description | 1 | 85 | `95c48b0bc11f` | 2026-12-11 16:55 | The shot spec. Write every shot so a renderer or another person can build it without guessing: what is on screen, where every figure and prop is, the  |
| shorts-playbook | 1 | 61 | `3ac8ce012b0f` | 2026-12-11 17:25 | The six Shorts modules as one connected assembly line — algorithm gate, hook formula, pacing, engagement, titles/thumbnails, upload strategy — and how |
| sound-and-music | 1 | 62 | `6e1417b06dfc` | 2026-12-11 17:16 | Design the sound of a film: the bed, the foley on every visible action, the silences, and the mix levels. Load it for every film with sound, and when  |
| story-and-hook | 1 | 161 | `d9a8280abb7a` | 2026-12-11 17:29 | Write the idea, the hook, the beat sheet and the caption script for a short film, and rewrite a film that a viewer did not understand. Load it before  |
| studio-standard | 1 | 115 | `cfbfddb105c8` | 2026-12-11 17:16 | The house bar for every video this studio makes, for any topic, length or channel. Load it first, before any other studio skill. It holds the clarity  |
| success-factors | 1 | 162 | `4d9e435244a4` | 2026-12-10 21:45 | The hundred factors that make short videos succeed, each written as a rule with the check that proves it. Load it when planning a film and again befor |
| virality-and-algorithm | 1 | 32 | `298275f321cf` | 2026-12-11 17:29 | The critic role. Reads a finished film against measured patterns from videos above 13M views and can fail a film that the technical gate and the grade |

## Library-level files

| file | lines | sha256 | last changed |
| --- | --- | --- | --- |
| CHANGELOG.md | 28 | `042db47b010578dbd7848c1d4120586c616746738d5421c1acc916ce91610f24` | 2026-12-11 11:59 |
| build_rules.py | 83 | `076be55c49cadff4d98f1f398d9e90576c88fc36b6b3c9587a4de51c35f18389` | 2026-12-11 12:50 |
| build_manifest.py | 139 | `db9e45afa578f1c031504c1d3a64b64b6a582ed29d38193f88d842a049d1c125` | 2026-12-11 11:59 |
| gate_rules.src.json | 194 | `34360dddb9628a9926815d6cc728ac4971076144be062f835132800fcf53a7d2` | 2026-12-11 16:55 |
| rules.json | 1848 | `b8a723922f66462420c7a2138b026227025439c9e37b16d5402e88b1fab4ffd7` | 2026-12-11 17:29 |

## Every file, with its hash

| file | lines | bytes | sha256 | last changed |
| --- | --- | --- | --- | --- |
| CHANGELOG.md | 28 | 3330 | `042db47b010578dbd7848c1d4120586c616746738d5421c1acc916ce91610f24` | 2026-12-11 11:59 |
| agent-design/SKILL.md | 78 | 4040 | `f5bf1fb86dea0b6ca8c865f8cd8e6bed1b1099d6a777cdcf4b717633dd5b5e31` | 2026-12-10 21:14 |
| auto-reframe/SKILL.md | 47 | 4219 | `90452efef226ec95eab8a63c132499183238256328c358980e5e2c897c75aa90` | 2026-12-11 17:16 |
| build_manifest.py | 139 | 5644 | `db9e45afa578f1c031504c1d3a64b64b6a582ed29d38193f88d842a049d1c125` | 2026-12-11 11:59 |
| build_rules.py | 83 | 3305 | `076be55c49cadff4d98f1f398d9e90576c88fc36b6b3c9587a4de51c35f18389` | 2026-12-11 12:50 |
| character-design/SKILL.md | 54 | 5809 | `81638377e5630db0628a0f184244da8b6c063292a133813f6189a6ad31773991` | 2026-12-11 16:55 |
| cinematography/SKILL.md | 77 | 8053 | `7fc9e0670df54faadd6ce1d9c0a423615776de7686b067af39299a9745f5acd0` | 2026-12-11 15:02 |
| colour-and-grade/SKILL.md | 70 | 4233 | `c84e5e90a930db37d4deed3061d1d699ff2f15882dc343979be7edcbdf9f79d2` | 2026-12-10 21:45 |
| competitor-stack/SKILL.md | 66 | 11146 | `c74a64b97f1e2e6c7d428a560031422d0a3c9a63e570ee0efd8c2bc1ab2f0fa8` | 2026-12-11 17:29 |
| costume-and-wardrobe/SKILL.md | 54 | 3075 | `5f678435e35152c7a6e51f2a858d6b2cbd45fc0338886eb3c8cc4d07e356a36a` | 2026-12-10 21:14 |
| creative-script/SKILL.md | 65 | 6370 | `fed19a68e3564149c1db72132e31fc6253f38fd25734f2dda7ffb5a4913e3e4b` | 2026-12-11 15:02 |
| drawing-and-colour/SKILL.md | 94 | 8199 | `0a36a009bbcb04298318e20fa064c36fb183a42a804609d36d0a7beeb1266ae8` | 2026-12-10 21:45 |
| edit-and-rhythm/SKILL.md | 119 | 12407 | `b1b154c52390ad235e75a2c6c4e3cb895c29248343562f659f1f2a5641ea6fa4` | 2026-12-11 17:16 |
| gate_rules.src.json | 194 | 6805 | `34360dddb9628a9926815d6cc728ac4971076144be062f835132800fcf53a7d2` | 2026-12-11 16:55 |
| highlight-mining/SKILL.md | 94 | 8812 | `c17aa3b97d712ee2bc1176d15925d304fdba71f11a2238e9976a8ba2148afebc` | 2026-12-11 17:16 |
| lighting/SKILL.md | 56 | 4905 | `7dd7198cb49574b5b07794c16c156b37fe3d7df9cd1f8d3c1fe488be21d0134d` | 2026-12-11 16:43 |
| marketing-and-distribution/SKILL.md | 31 | 7042 | `a809d1ce5b53c1b214826a3c4bbe0c831a8c36b0a0a439fad0b87fa62d592f97` | 2026-12-11 17:29 |
| movement-and-animation/SKILL.md | 146 | 14580 | `52edaeb406f2ab860fa42be9d974f629c9591df1deeff534582cae50374dcdff` | 2026-12-11 16:47 |
| product-3d-modeling/SKILL.md | 142 | 8078 | `58f235915b25bf9cb13ccbce63c3f6194e9058003646eb191d93d1368fa0a2de` | 2026-12-11 15:54 |
| production-design/SKILL.md | 52 | 5089 | `c8ac425d66531695800ce54451dd288ed810e48b30beae69c082b64ddd83c5f0` | 2026-12-11 17:16 |
| qa-gate/SKILL.md | 11 | 771 | `f6fe0191b6555fd2035afaa2f7443b0a655d5f3b28ef161318847fc24ed76f84` | 2026-12-11 17:16 |
| qa-gate/check.py | 60 | 2736 | `e8f41e27ab4670d2b9e40d6be82c252d6f38a1e432f78daef2dfe37826fd4d6b` | 2026-12-10 21:14 |
| render-pipeline/SKILL.md | 94 | 4229 | `da0db949324aa871fdea6f29385424b88e0c5f0574743883f71bcccb4ce3c30c` | 2026-12-10 21:14 |
| rules.json | 1848 | 81999 | `b8a723922f66462420c7a2138b026227025439c9e37b16d5402e88b1fab4ffd7` | 2026-12-11 17:29 |
| scene-description/SKILL.md | 85 | 7175 | `95c48b0bc11f595b18dedc52aa1a5cea55762c6489bbd58544fe2b67bf5c0943` | 2026-12-11 16:55 |
| shorts-playbook/SKILL.md | 61 | 11486 | `3ac8ce012b0fbeeda9bf255ed26dc8f5c5c5f3ecd515e05188795c07c1679373` | 2026-12-11 17:25 |
| sound-and-music/SKILL.md | 62 | 5077 | `6e1417b06dfc9e2b07d4b2da28b8fa8e6be3f16591fe4fab39154add6cf7d70d` | 2026-12-11 17:16 |
| story-and-hook/SKILL.md | 161 | 25581 | `d9a8280abb7adf171088c179c66ec0dc550a6f95460c45b8832f8b2b2d98f2d6` | 2026-12-11 17:29 |
| studio-standard/SKILL.md | 115 | 19105 | `cfbfddb105c83c5ecc7fcff2f0a820ed341d84329be64146e27cbde382fb16fe` | 2026-12-11 17:16 |
| success-factors/SKILL.md | 162 | 11403 | `4d9e435244a4d9f9c968d54c3d8ca097773ff617821e38112d883f5fd584239e` | 2026-12-10 21:45 |
| virality-and-algorithm/SKILL.md | 32 | 4526 | `298275f321cf324f653d06ec40099566587e41fff7292a341b90e1a91818f3ba` | 2026-12-11 17:29 |

## Verify

```
cd /downloads/studio/skills && python3 build_manifest.py --check
```

`--check` recomputes every hash and the digest, and exits non-zero if any file on disk differs from this manifest.
