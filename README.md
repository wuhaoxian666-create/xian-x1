# XIAN-X1 — AI Film Production Skill

**Version:** 2.2.0  
**Format:** Agent Skills-compatible folder (`SKILL.md` + references/workflows/templates)  
**Primary language:** Chinese with English prompt support

XIAN-X1 helps an AI assistant guide a user from story concept to production-ready cinematic assets and prompts. It is designed to be portable; individual platforms may require different import or agent configuration steps.

## Contents

- `SKILL.md` — skill entry point and routing logic
- `references/` — reusable creative and technical knowledge
- `workflows/` — repeatable production procedures
- `templates/` — shot list, asset register, continuity bible
- `examples/` — a compact sample character-driven short-film brief

## Install / use

1. Download and extract this folder.
2. Place the `xian-x1` folder in the skill directory supported by your AI agent.
3. Ensure the platform loads `SKILL.md` as the skill entry point.
4. If the platform does not support Agent Skills, paste `SKILL.md` into its project instructions and attach the relevant reference files.
5. Ask: “Use XIAN-X1 to develop a character-driven short film.”

Platform support and import conventions vary. A GitHub URL alone does not guarantee every AI platform will automatically load the skill.

## Suggested GitHub repository

Create a **public** repository named `xian-x1`, then upload the contents of this folder to its root. Keep releases tagged (for example `v2.1.0`) and use branches for substantial revisions.

## Version notes

### 2.1.0
- Introduces a platform-neutral Agent Skills structure.
- Adds character-driven short-film workflow.
- Adds continuity bible, shot list, asset register, and quality-control templates.
- Separates still-image prompts from video-motion prompts.
- Adds explicit creative approval gates and iteration rules.

### Migration note
This package is a standardized V2.0 foundation. It does not claim to contain every private or historical detail from earlier V1.2 archives unless those source files are supplied and merged.


## V1.6.0 additive update
- Adds the Cinematic Director Engine: physical light/material response, four-layer action, physicalized performance, shot grammar, visual motifs, rhythm, model adaptation, and QC.
- Preserves prior XIAN-X1 style, storycraft, continuity, identity/skin locks, and silent-audio defaults.
- Full guide: `references/cinematic-director-engine.md`.


## XIAN-X1 V1.7.0 additive review update
- Adds ROUTE A: five-dimension storyboard review.
- Adds ROUTE B: five-dimension AI video prompt risk review, audited CUT by CUT.
- Routes storyboard input and video-prompt input separately; mixed input is reviewed as storyboard first, then prompt.
- Adds independent reference guides and copy-ready templates under `references/` and `templates/`.
- Adds EP02 comedy rhythm and motivated ONEWOOD lighting-depth guidance.
- Preserves existing character/skin locks, JAC integration, Cinematic Director Engine, and silent-audio policy.
