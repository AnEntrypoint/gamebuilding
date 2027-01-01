# Review

Judging whether a change is really better, and finding the true cause when something looks wrong.

**Bottom line: judge matched views that can overturn your favourite, attack the weak angles, and report exactly what was and was not seen.**

Numbers here are unmeasured starting points.

## Valid evidence

- Confirm the running game loads the new file and the screen shows the new revision. A changed export, a cache or a placeholder can mislead.
- The editing master is not proof of what ships. Source, version, placed instance and what it is bound to are separate things.
- Discard captures that are blank, tiny, or pixel-identical to the other side (compare decoded pixels).
- Record a view so it can be replayed: revision, position, aim, field of view, viewport and render size, weather, animation phase, occluders. Mark it planned or observed.
- A change to a source, shared material or light voids every view it touches.
- Only what a change touches is void: a new title voids no picture of the geometry, while a changed bolt voids its contacts and shadows.
- Confirm a replay by foreground landmarks filling the same parts of the frame, not by matching numbers. Record only the camera of an owner who agreed to it.
- A blocked camera proves occlusion, not correctness. Never present a cutaway as gameplay.
- One lucky run is not proof: a fixed-seed case, then fresh ones.
- Filled-in fields, fresh wording and self-given scores are not quality.

## Compare

- Matched (one variable changed) and adversarial (worst angle, timing, input). Do both.
- Include a view where the old version looks good: a fix can ruin what worked.
- Set the current version against the best earlier one, a challenger and a version with something removed. Keeping the original can win. If all fail, question the shared assumption.
- A structural alternative differs in construction, not tint.
- Blind it: random sides, key kept apart, include greyscale and blurred thumbnails, judge before reading cost or method.
- Judge realism against a real reference and style against the project's own rules. Compare quality with a shipped real-time game at the same screen size, not a promo still or offline render.

## A second pair of eyes

Give a fresh reviewer only the brief and unlabelled views. Ask: what is this, what would you do next, where does the illusion break first?

## Attack

- Judge old against new before rereading why you changed it.
- Then try an angle or motion extreme you did not tune for: behind, low, edge-on, mid-travel, neglected secondary parts.
- Check parts isolated, assembled and live.
- Take three views more than 20 degrees apart (silhouette, joint, blind side), new ones each pass. Fixed close-up angles come from a stored seed, so retries cannot pick the kind one.
- Inspect neglected secondary parts before the expressive centrepiece, and hidden joins on a copy with the obstructions removed.
- Score a view by its weakest quality, not the average, and score fit to the request separately.
- Check materials as a set, from two views: value, light response, shape language.
- "Uncertain" stays open. For the biggest weakness, try a structurally different answer at play scale.

## Diagnose

Before fixing, write the defect, the change and what would prove it wrong. Change one cause per candidate: parent transform before offsets, base shape before smoothing, contact before detail.

| Symptom test | Reading |
|---|---|
| False seam, viewed clay, then normals, then final under a moving broad light | in clay: geometry; highlights only: smoothing, tangents, roughness; distance only: filtering, padding; flicker: coplanar faces |
| Normal map disabled | seam stays: geometry or normals; goes: UVs, tangents, colour space |
| Highlight fixed under every light and angle | painted into the wrong channel |
| Floating gap flips with the lens | projection or shadow |
| Gap persists unlit | pivot or attachment; recheck siblings after moving an origin |
| Gap only in motion | timing, weights, stale parent |
| Decal or projection | first send a numbered asymmetric grid through the same mapping and clipping; view reversed, moving, far |
| Fake depth suspected | matched 16-bit linear depth pair with one shared near and far |

Never merge imported vertices to hide a seam. An asymmetric landmark catches mirrored meshes, text and arrows; correct normals do not.

Replay the exact failed view first, then hunt elsewhere; never swap a hard view for an easy one. A changed symptom is a new finding. A repair that breaks something stronger is reverted.

## Report and hand over

- Narrow claims: "near roller stayed seated for a full cycle from the left; rear unverified", never "all fixed".
- Report a defect with place, trigger and persistence.
- Hand-off: at PLACE, CHANGE; tried ROUTE on DEVICE with N players; outcome and exception; try ONE action. No blank filled with a hope.

---

An agent follows the same rules from [SKILL.md](../SKILL.md), sections 5 and 12, and does not need to read this page too.
