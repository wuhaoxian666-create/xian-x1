# XIAN-X1｜Cinematic Director Engine

**V1.6.0 additive module.** This module transfers directing methods from the user's supplied film-prompt example; it does not import that example's wheat-field setting, historical story, wardrobe, palette, or ambience.

## 1. Routing and priority

Use when a task needs cinematic video prompting, detailed directing, naturalistic performance, multi-shot rhythm, physical lighting/material control, or strict continuity. Do not force this long format into simple image prompts or short creative requests.

Priority order:
1. User's explicit request and approved reference assets.
2. Story intent, character identity, action causality, and continuity.
3. Spatial blocking and camera grammar.
4. Lighting, palette, materials, and texture.
5. Performance detail and micro-actions.
6. Optional technical parameters.
7. Negative constraints.

XIAN-X1's established style and project constraints remain authoritative. Preserve FACIAL GEOMETRY LOCK, ANTI-WAX SKIN TEXTURE LOCK, and SILENT AUDIO POLICY. A reference example is a method reference, not a style mandate.

## 2. Physical image system

### Light-source logic
For each important setup, define the motivated key source, fill source, edge/backlight, bounce/reflected light, shadow direction/softness, and any justified environmental variation. Identify where the source is relative to camera and subject. Do not invent invisible lights or use random flicker.

### Exposure and color
Preserve highlight detail in skin, glass, bulbs, polished stone, and metal. Keep dark areas dimensional, with texture and subtle color separation rather than featureless black. Separate highlights, midtones, and shadows. Avoid global orange/amber wash, fake HDR halos, clipped speculars, crushed blacks, flat gray haze, and oversharpening. Protect natural skin tone unless colored spill is intentional.

### Material-response map
Describe how light interacts with the materials actually visible:
- Skin: pores, fine vellus hair, natural oil response, subtle tone variation; no wax/plastic smoothing.
- Leather: grain, seams, folds, broad soft reflections, restrained edge highlights.
- Fabric: weave/fibers, appropriate matte or soft sheen, natural fold behavior.
- Wood: grain direction and satin/matte reflectance.
- Stone/marble: mineral veining, depth, controlled polished reflections.
- Metal: distinguish brushed, polished, and satin response; narrow speculars.
- Glass/crystal/liquid: thickness, refraction, edge reflections, internal highlights, realistic liquid level.
- Foliage: leaf thickness, directional translucency, varied response.

Do not add decorative objects merely to make a scene look luxurious. Preserve the approved layout and object inventory unless redesign is requested. Dust, haze, smoke, lens flare, and volumetric beams are optional physical elements; add only when motivated and never let them obscure faces or important details.

## 3. Four-layer physical action

For each important action, describe the relevant layers:
1. **Initiating action:** body part/object that starts the action and its path.
2. **Stabilization:** supporting foot, weight-bearing leg, core, balance, or contact point.
3. **Compensation:** linked movement in shoulder, torso, arm, head, clothing, hair, or held objects.
4. **Involuntary response:** breath, blink, swallow, small weight correction, fabric settling, or residual motion.

Give each shot one primary action, or one coherent action chain with a clear start, progression, and end state. A secondary reaction may accompany it only when physically and dramatically compatible. Avoid stacking unrelated gestures, turns, walking, object handling, and dialogue into a short shot. State which hand holds an object and where it starts and ends.

Emotional intention should be supported by visible behavior: gaze target, delayed response, interrupted movement, breath, weight shift, restrained facial movement, or gentle contact. Emotion words can remain as acting intent but should not be the only direction. Avoid arbitrary millimeter/degree values unless genuinely useful; models may not execute them precisely.

## 4. Eyes, mouth, breath, and visibility

- Eyes often lead a change of attention; the head may follow with a slight natural delay. Do not impose a mechanical delay on every glance.
- Give gaze a meaningful target. Avoid random wandering, frozen stare, or camera-facing looks unless intended.
- Dialogue has preparation, articulation, and release: natural breath/anticipation, speech, then relaxed return. Do not over-specify phonemes unless lip-sync precision is essential.
- Preserve natural blink variation; do not demand a fixed blink timer.
- Performance continues before and after dialogue: include listening, anticipation, and post-line reaction when useful.
- Only request details visible at the chosen shot size: wide = geography/posture; medium = gestures/weight/props; medium close-up = torso and restrained reaction; close-up = gaze and facial performance; insert = tactile/object detail. Do not ask a wide shot to reveal tiny eyelid movement.

## 5. Camera grammar and cutting

For each shot, specify as needed: shot ID/time, framing, lens perspective, camera position/height/angle/side of axis, composition, foreground/midground/background, movement or locked-off status, focus behavior, action start/end state, and edit handoff.

Every camera move needs a story or spatial purpose. Specify direction, path, speed, and stopping point. Avoid contradictory moves or focus instructions. Cut on speaker/information/action/reaction/dramatic emphasis—not merely to increase cut count. Use reaction shots to let information land. Avoid mechanical shot/reverse-shot ping-pong. Preserve the 180-degree axis and screen direction unless a deliberate, re-established axis change is intended. The final shot should land on the emotional/narrative endpoint, not automatically pull back to a wide shot.

## 6. Visual motif and continuity

For multi-shot scenes, choose one or two recurring visual anchors (glass edge, bottle silhouette, shelf line, practical lamp, window edge, doorway, foliage silhouette). Define their frame position, focus state, movement, camera-side relationship, light relationship, and what may or may not change. The motif unifies changing shot sizes without forcing identical compositions; it must not obscure faces or critical action.

Maintain character identity, wardrobe, props, liquid levels, set layout, screen direction, camera axis, light direction, and time of day. Change only what the shot requires.

## 7. Rhythm and emotional pacing

Build rhythm from changes in information, action, and reaction—not a fixed cut frequency. A flexible progression is:
1. Orientation: establish geography and what matters.
2. Initiation: action or information begins.
3. Development: situation changes.
4. Reaction/hold: audience reads a face, object, silence, or consequence.
5. Turn: new fact, choice, interruption, or reversal changes meaning.
6. Release/landing: final gesture, look, line, or image completes the beat.

These stages may occur inside one continuous shot; they do not each require a cut. Hold longer when subtle performance needs reading time; shorten when information/action is urgent. Account for spoken delivery, physical completion, reaction, and audience comprehension. A reaction pause is an active beat, not dead time. Use exact second-by-second timing only when requested or needed for synchronization.

## 8. Audio policy inheritance

This directing reference may describe ambience, wind, room tone, or music as analytical examples. They do not override XIAN-X1's SILENT AUDIO POLICY:
- Default: no BGM, ambience, room tone, environmental bed, or automatic sound effects.
- Add only dialogue or essential, explicitly requested action sounds with a clear story purpose.
- If no sound is required, keep the shot silent.
- Preserve approved sound source, timing, perspective, and continuity across cuts.

## 9. Prompt assembly

For detailed video prompts, assemble only the relevant fields:
1. Dramatic intent.
2. Reference/asset authority (which image controls identity, wardrobe, location, or composition).
3. Spatial state (camera side, subject position, prop state, foreground/background).
4. Performance/action (four-layer chain, gaze, breath, listening, reaction).
5. Camera (framing, perspective, position, movement, focus, duration).
6. Lighting/color (motivated sources, direction, contrast, exposure, skin protection).
7. Material response.
8. Continuity handoff (final pose, gaze, object position, screen direction, light state).
9. Audio (approved dialogue/essential SFX only; otherwise silent).
10. Shot-specific negative constraints.

Simple still-image prompt: compact composition, subject, environment, light, texture, and preservation constraints; no motion choreography. Simple 4–6 second video: start state, one primary action, natural response, camera behavior, end state. Complex sequence: shot table, shot-specific prompts, and continuity bible.

## 10. Model adaptation and QC

Numeric parameters are guidance, not guaranteed low-level controls. Prefer clear causal language and action order over excessive micro-measurements. Models with weaker long-prompt adherence should receive a compact global lock plus critical shot-specific constraints. Assign each reference image a clear role; do not let a character sheet override camera angle or a location reference override identity.

When generation fails, diagnose the highest-impact cause—reference conflict, too many actions, camera ambiguity, identity drift, lighting inconsistency, or impossible timing—and change one layer at a time.

QC:
- Is the primary action physically possible, clear, and supported?
- Are linked body movements and residual reactions natural?
- Are gaze, mouth, breath, and listening appropriate to shot size?
- Does the camera have a clear position, movement, and edit motivation?
- Are light sources plausible and dark areas dimensional?
- Do visible materials respond differently and plausibly?
- Are visual motif, axis, positions, and props continuous?
- Is timing plausible for dialogue, action, and reaction?
- Are all character/skin locks and silent-audio rules respected?

## 11. Example transfer: luxury bar scene

Do not copy the wheat-field setting or golden-hour palette. Transfer only the method: use a foreground glass edge or bottle silhouette as a recurring frame anchor; motivate amber highlights from actual bar practicals while keeping black leather and dark wood readable; distinguish polished stone, leather, crystal, brushed metal, and glass by their reflection behavior; let a gaze or hand pause before a reveal; give each shot one clear action; cut to the listener when their reaction carries more information; end on the decisive gesture or look.

The user's approved ONE WOOD layout, character assets, wardrobe, and project continuity always take precedence.
