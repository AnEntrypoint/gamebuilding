# Performance and teamwork

**Bottom line: find the bottleneck before optimising, and measure it the same way before and after.**

## Frame time

- Budget from a comparable shipped asset and the frame time, not a universal triangle cap. 60 fps is 16.7 ms.
- Find which is the limit: vertices (simplify, instance), pixels (less overdraw and fewer samples) or CPU (batch, stop rebuilding).
- Instance repeats, batch static things by area, and confirm draw calls fell.
- Count split vertices, draw calls and texture memory in the export, not source triangles.
- Remove faces that are never seen, after checking motion and shadows.
- Level of detail only where it changes something, with hysteresis; watch approach and retreat for popping.
- Scale reads, iterations and particles by a detail factor. Cut spare shadow taps, resolution and distant relief first; keep the key light, contact shadows, material identity, controls and rules.
- Foliage: trimmed cutouts. Blend only what is truly see-through.

## Measuring

- Same route, camera, light, population, resolution and device; warmed up; at least 3 samples each side.
- Report median and slow frames. One FPS reading and a screenshot are not evidence.
- A narrow window is not a phone.

## Several agents

- One lead splits and integrates. Each worker owns separate files; two jobs on one file run in sequence.
- Every worker returns proof. The lead plays the combined result.
- Wait for completion notices; never poll.
- Exact edits only: replace text that matches once, create only files that do not exist, and recheck that nothing changed in between.
