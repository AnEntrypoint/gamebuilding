# Models

Building objects and mechanisms that make sense, from first block to finished file.

**Bottom line: start from the job the thing does, block it, check it in the game camera, then topology, UVs, bake, motion and LOD. A change early voids the stages after it.**

Numbers here are unmeasured starting points.

## Start from the job

- Where do hands go, what carries weight, where does the closed thing go when open, what moves with its carrier? Answer before reading the old mesh.
- Trace every weight and pull to a support. Floating plates and bolts into air give it away.
- Name each meeting continuous, designed seam, nested or moving pair. Study the hardest apart, in section and restored; start there on one representative piece.
- For things that are used, held, opened or reached into, write required against available clearance and the worst pose.
- Inventory parts with stable ids before joining. After a replacement, hide the new part to find leftover variants, buried duplicates, stale collision and ghost shadows.
- On a structural miss, rebuild from how the part is made, held, moved and worn, not from the old cage.

## Block and form

- Work in metres. Set origins, pivots, sockets and hinge axes first. Apply scale and fix negative or uneven scale before bevel, bake or bind.
- Try one structurally different massing as an independent copy, with the original locked as control. A tint is not an alternative.
- Make the control an independent copy, not a linked one, and check for shared material data, or the baseline moves with the trial.
- Put the assembly origin at a repeatable point (sill centre at floor height) with one asymmetric landmark, so import offsets and mirroring show.
- Test silhouette and sky gaps at in-world size from the game camera, through the motion range, with colour, text, bolts and effects off. Quiet busy rhythm before brightening the focus.
- For organic or distinctive forms, if a plain ellipsoid or swept tube explains it as well as your model, find the lost plane or axis change and rebuild. Plain stock (swept rails, turned rims) is fine.
- Refine a whole level from one fixed parent; panel-by-panel fitting drifts.

## Geometry and topology

- Real geometry for silhouette, openings, moving gaps, latch undercuts, proud pins, contact, collision and needed shadows. Test what may flatten by moving sideways. Detail moved to a map leaves the mesh.
- Openings have jambs joining both skins; blind recesses have backs.
- Both halves of a seam or socket come from one profile; apply clearance once.
- Bevel where a highlight should show thickness. Keep silhouette error under 1 px: `error * viewport_height / (2 * distance * tan(vertical_fov / 2))`.
- Quads in the cage; loops at openings; a hinge gets a ring on the pivot and support each side. Poles and triangles stay off bends and highlight ridges.
- Never merge by distance across a whole mesh. Triangulate before baking and keep the diagonals.
- Measure fits on the evaluated surface: subdivision narrows gaps and softens catches.
- Delete covered faces only if motion, damage, shadows and reflections never reveal them.
- After retopology or shrinkwrap, check the underside of thin parts for points snapped to the opposite wall.
- Procedural meshes: build once per parameter value, never per frame. To move parts, make each its own object or move vertices in a shader, and set bounds that cover every pose.

## Mechanisms

- Rigid parts keep their size. If pitch contracts, height grows; model the slot. For longer variants add a bay; stretching distorts pins and rollers.
- Crossing strips sit in separate depth planes; count pins and washers; check mid-travel, where interference often peaks.
- Clear passage = opening minus folded stacks minus protrusions, full height and diagonal. Never shrink collision to rescue it. Worked: 2.40 m jambs less two 0.32 m packs less a 0.06 m handle leaves 1.70 m, so a required 1.80 m fails.
- Put a rotating part's origin on its measured spindle, and do not apply a carriage's travel twice to its child.
- State each joint as seat (gap range includes 0), insert (below 0) or clearance (above 0). Every part reaches a root through non-clearance joints.
- Overlap tests miss flush, enclosed and near-miss pairs: section and look, sweep hinges. Give each candidate contact pair a verdict (seat, separate, defect) and make the counts add up.

## Handedness

Check each instance in its owner's frame (parent, joint, tip, working face) and ask what rules out the mirrored version. Name left and right from a world landmark, try release from both sides, and keep an asymmetric mark to catch mirrored import. Never fix a wrong side by flipping faces.

## Collision

Simple convex pieces per solid span, never across an opening. Walk its edges, cross thresholds diagonally, try both sides of a moving door and aim through openings. Look for invisible ledges.

## UVs and baking

- Seam on hidden returns and hard edges; a hard edge needs a UV split. Give visible surfaces more texels than undersides. Mirror or stack only where lettering, wear and tangents allow; reuse trim sheets for repeated borders.
- Texel arithmetic: a 2 mm line at 1.6 texels/mm is under one texel after two mips; enlarge it.
- Gutter at least `max(8, size / 64)` px, with edge colour extended well past it; wrap tiles, fill empty normal space with (128,128,255), inset non-repeating UVs half a texel.
- Finalise triangles, UVs and normals first. Include the base under floating detail; bake high/low pairs isolated.
- Bake reach: tallest stud plus deepest groove, then isolate close neighbours, or a strap 2 mm away bakes in. For an automated remesh baked from its source, start cage 4% and ray 8% of the largest dimension.
- Confirm each detail source is hit; misses are silent. Clear a shared atlas once, and save or pack baked images.
- No moving part's shadow in a bake. Keep lettering out of wear masks; polish lowers roughness without exposing metal.
- Read a bake failure by its look:

| What you see | Cause |
|---|---|
| A blank island | inactive target, wrong UV set or missed rays |
| A doubled stamp | a neighbour winning |
| Stretched lettering on a bevel | skewed rays |
| A mirrored part that reads inside out | mirrored UVs or transform; check those before flipping green for the set |

- Uneven clearances need a custom cage, not one extrusion. When separating parts to bake, move high and low together and restore pivots afterwards.
- Before auto-remesh weld only exactly coincident vertices and keep hard edges sharp (about 35 degrees).
- Check UV area against surface area per half (left/right, front/back, top/bottom) to find starved faces.

## LOD

Reduce every level from the same parent, with the same origin, mounts, travel and open area; a far grille must not become a slab. Before decimating, lock open edges, material borders, UV seams, sharp edges and silhouette rims.

## Export gate

Inspect the written file, then import into an empty scene. Fail on more than two faces per edge, inconsistent winding, holes in closed parts, loose vertices, zero-area faces, missing tangents with a normal map, external references, lost skins or clips, or a broken budget. Write to a temporary name, inspect, then rename.

Passing is necessary, not enough: sampled checks miss thin spikes and gaps, so also view wireframe, sections and shading. Compare seam position and normal per face corner, not vertex id (about 1e-5 m, 2 degrees).

Keep the editable cage, sculpt levels, masks and bake setup with the version, and test restoring them.

## Looking

Judge the whole in the player view before close-ups. Then 8 directions plus top and underside, and 15-degree steps or a continuous turn with a sweeping highlight, as grey clay, wireframe, depth and raking light.

---

An agent follows the same rules from [SKILL.md](../SKILL.md), section 7, and does not need to read this page too.
