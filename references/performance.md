# Performance

Finding what slows a game down, and fixing it without hurting play.

**Bottom line: find the bottleneck by symptom and subtraction, measure it the same way before and after, and never buy speed with the player's read of danger.**

Numbers here are unmeasured starting points.

## Measure

- These move separately: load to first action, frame time, movement hitches, input delay, resolution, sim rate, network consistency.
- Same route, camera, light, population, resolution and device. Keep cold and warm runs apart, alternate A/B order, at least 3 samples each.
- Test still, walking, fast turn, busiest moment, return, plus one rush scene with every mover and effect and a real action, on arrival and after repeats.
- Report median, p95 and worst reproducible from at least 60 warmed frames against a budget (60 fps is 16.7 ms). A gap inside repeat noise is no win. One FPS reading is a snapshot; never invent percentiles.
- State render size. A quarter-size render is neither equal cost nor exactly four times cheaper. A narrow window is not a phone.
- A first-view freeze: repeat with the asset already loaded and from a truly fresh start. Stutter only when walking: compare turning in place, walking without turning, and crossing one boundary twice.
- Frame time does not scale with pixel count, since geometry and simulation scale differently.
- "Fewer triangles", "smaller file", "better p95 on this phone" and "full resolution everywhere" are four claims; report the one measured.

## Find it

| Symptom | Suspect |
|---|---|
| Freezes on first sight only | preparation, initialisation |
| Slow only when walking | visibility, LOD swaps, movement-tied updates |
| Slow with mist or glass | overdraw; toggle layers |
| Slow looking away | unculled or oversized batches, inactive logic |
| Slower per player | per-player animation, searches, sync, audio |
| Smooth but unresponsive | focus, authority, sync |

- Confirm a cause by reversible subtraction in a copy. CPU and GPU times overlap; do not add them.
- Flat part-ID colours from play cameras, beside triangle and texture figures, show cost on pixels nobody sees. An additive tint per layer shows overdraw.
- Switch off each effect and material layer; delete what nobody misses.

## Fix

- Budget from a comparable shipped asset and the frame time, not a universal triangle cap.
- Vertex bound: simplify, instance. Pixel bound: less overdraw, fewer samples. CPU bound: batch, stop rebuilding, move heavy pure work off the main step.
- Instance repeats and confirm draw calls fell. Batch static things by material and view region, never all into one mesh or across joints; a giant batch keeps unseen floors expensive.
- Count split vertices, draws and texture memory in the export. Embedded texture share is total image bytes over total distinct file bytes; cutting triangles cannot remove texture bytes.
- Foliage: trimmed cutouts; blend only the truly see-through.
- Force each LOD in game and compare at identical framing, with hysteresis; file names and extra glTF nodes neither switch LODs nor instance.
- Impostors only where players cannot get close or around. Set collision and shadow casters apart from render LOD, so visual switches never change play.
- Scale cosmetic counts, shader steps and cosmetic physics by a detail setting, and area counts by detail squared. Never scale base visuals, hit tests, controls or rules.
- Under load cut distant relief, spare shadow taps, resolution and decorative reflections first; keep key light, contact, hazard and direction cues, material identity, controls and rules. No preset required to play; avoid oscillating thresholds.
- Simplify until loss shows, restore only what caused it, then judge all reductions together and replay: small losses add up.

---

An agent follows the same rules from [SKILL.md](../SKILL.md), section 13, and does not need to read this page too.
