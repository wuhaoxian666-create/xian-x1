# Quality Control

Score 1 (poor) to 5 (excellent); attach evidence or a concrete note to every score.

| Category | Check |
|---|---|
| Story clarity | Is the character's goal and the scene change understandable? |
| Performance | Are gestures, gaze, timing, and emotion believable? |
| Identity | Does face, hair, body, wardrobe, and accessories remain consistent? |
| Spatial continuity | Do positions, geography, eyelines, and screen direction match? |
| Temporal continuity | Do light, weather, props, and time remain coherent? |
| Camera | Is framing and movement motivated and physically plausible? |
| Lighting | Does the direction, contrast, and source logic match? |
| Color | Are palette and contrast stable across shots? |
| Motion | Are body mechanics, cloth, hair, and object interactions credible? |
| Sound | Are dialogue, ambience, foley, and music rules respected? |
| Technical | Does aspect ratio, duration, resolution, and platform format meet the brief? |

## Critical failures
Any identity swap, broken geography, unexplained prop state change, unwanted text/logo, or violation of a hard user constraint is a critical failure regardless of average score.

## Iteration protocol
1. Name the most visible failure.
2. Identify its likely cause.
3. Change the smallest set of prompt variables.
4. Regenerate and compare.
5. Record accepted prompt and version.
