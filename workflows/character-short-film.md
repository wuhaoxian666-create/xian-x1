# Character-Driven Short Film Workflow

## Gate 1 — Brief
Confirm runtime, aspect ratio, genre, audience, platform, cast, locations, dialogue, and constraints. If the user has no concept, propose three distinct loglines and recommend one.

## Gate 2 — Story approval
Deliver logline, theme, protagonist desire, obstacle, stakes, beat sheet, synopsis, and ending image. Ask for approval before shot breakdown.

## Gate 3 — Visual bible approval
Translate references into camera, lighting, palette, production design, performance, and edit rhythm. Keep a consistent palette and lighting logic.

## Gate 4 — Asset lock
Create character, location, prop, wardrobe, and voice descriptions. Assign stable IDs (CHAR-01, LOC-01, PROP-01). Record reference-image authority and immutable details.

## Gate 5 — Shot list
Break the story into shots. Each shot must have a purpose and a clear start/end state. Track screen direction and geography. Avoid excessive coverage that adds no story value.

## Gate 6 — Prompt pack
For each approved shot, produce:
- image keyframe prompt
- video prompt
- negative constraints
- reference assets required
- expected duration and aspect ratio

## Gate 7 — Generation review
Ask the user to compare the generated result against the target. Diagnose the largest mismatch first; change one major variable at a time.

## Gate 8 — Edit and sound
Specify shot order, transitions, pacing, dialogue / voice-over, ambience, foley, and music policy. Respect user instructions such as “no BGM, SFX only.”

## Gate 9 — Final QC
Run the checklist in `quality-control.md`. Record unresolved issues and accepted deviations.
