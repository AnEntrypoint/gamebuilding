# Models

**Bottom line: block the form, check it in the game camera, then topology, UVs, bake, materials, motion, level of detail. Each stage is wasted if an earlier one changes.**

## Before detail

- Work in metres. Set origin, pivots, sockets and hinge axes first. Apply scale, and fix negative or uneven scale, before bevel, bake or bind.
- Try one structurally different massing (not a recolour) before detailing anything open to design.
- Start on the hardest join of one representative piece; a flat sample proves nothing.
- Keep an editable master and a repeatable export. Simplify a copy.
- If an ellipsoid or a swept tube explains the form as well as your model does, rebuild.

## Geometry

- Real geometry for silhouette, openings, moving gaps, contact, collision and needed shadows. Bake the rest.
- An opening has a jamb joining both skins; a blind recess has a back.
- Make both halves of a seam or socket from one profile; apply clearance once, on one side.
- Bevel edges where a highlight should show thickness.
- Segment by projected error: `px = error * viewport_height / (2 * distance * tan(vertical_fov / 2))`, under 1 px.
- Collision is simple convex pieces per solid span, never across an opening.

## Topology

- Quads in the editable cage, loops around eyes, mouths and openings.
- A hinge has a ring on the pivot and support either side, with more room on the stretch side.
- Keep poles, fans and triangles off bends and highlight ridges. A triangle on a quiet flat is fine.
- Subdivide only where curvature needs it.
- Never merge by distance across the whole mesh.
- Triangulate before baking and keep those diagonals.

## UVs and baking

- Seam on hidden returns and at hard normal edges. Give visible surfaces more texels than undersides.
- Padding: 8 px at 1024, 12 px at 2048.
- Selected-to-active start for a metre-scale prop: extrusion 0.015 m, ray 0.06 m, 16 samples; then fit the cage to real gaps. Split or explode tight parts.
- Before baking relief, confirm each detail source is actually hit. Misses vanish silently.
- Verify by sampling inside real UV islands after reimport, under a moving light.

## Fit

- State each joint: seat (gap range includes 0), insert (gap below 0) or clearance (gap above 0).
- Every part must connect to a root through a non-clearance joint, or it floats.
- Overlap tests miss flush, enclosed and near-miss pairs: cut a section and look. Sweep hinges through their whole range.
- Accept a correction only if it improves the target and worsens nothing.

## Rigs and motion

- Debug in order: rest transforms, hierarchy, weights, correctives, export.
- At most 4 influences, weights summing to 1, tested after quantisation.
- Test extremes and halfway, reversed and interrupted. Twist collapse needs twist bones; pose pinches need correctives.
- Retarget rest-relative rotations, scale translation by limb length, give root motion one owner.
- Lock planted feet and grips in the frame of what they touch, rotation included. Drive walk phase by distance, not time.

## Export gate

Inspect the written file, then import it into an empty scene. Fail on: more than two faces on an edge, inconsistent winding, holes in closed parts, loose vertices, zero-area faces, missing tangents with a normal map, external file references, lost skins or clips, or a broken budget for triangles, bytes or material slots. Write to a temporary name, inspect, then rename.

## Looking

Judge the whole in the unedited player view before any close-up. Then turn it: 8 directions plus top and underside, as grey clay, wireframe, depth and raking light. Compare old and new with the same camera and light, unlabelled.
