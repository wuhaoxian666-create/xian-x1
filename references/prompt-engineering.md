# Prompt Engineering Reference

## Still-image prompt order
1. Task and reference authority
2. Subject and observable pose
3. Environment and composition
4. Camera position / framing / lens intent
5. Lighting
6. Color and texture
7. Realism / material detail
8. Preservation constraints
9. Relevant negative constraints

## Video prompt order
1. Starting frame and scene state
2. Subject action (observable, physically plausible)
3. Camera movement (or explicit locked camera)
4. Environmental motion
5. Timing / pacing only where needed
6. Ending frame and subject state
7. Continuity locks
8. Negative constraints

## Good constraints
Prefer precise constraints:
- “Keep the camera locked; no pan, tilt, zoom, or reframing.”
- “The character remains in the same coat and hairstyle throughout.”
- “Preserve the reference room layout and object positions.”
- “No added people, signs, logos, subtitles, or music.”

Avoid contradictory or redundant negatives. Do not ask for impossible simultaneous camera states.

## Platform adaptation
A platform-neutral prompt is the source of truth. Add platform-specific syntax only after the target model is known. Keep the creative intent unchanged when adapting.
