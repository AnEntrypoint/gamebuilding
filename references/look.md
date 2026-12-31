# Look

**Bottom line: fix views from the player's eye, then improve in order: scale and data, direct light, bounce, shadows, surfaces, film, stability.**

Numbers here are unmeasured starting points.

## Method

- Fix views before changing anything: first frame, worst shadow seam, grazing close-up, moving subject, bright-to-dark crossing, busiest moment. Lock exposure for material comparisons; capture still and moving, desktop and phone.
- Name the expected difference and one region that must not change.
- Keep art direction, intended darkness, silhouettes, UI, collision and camera. Do not turn a flat illustrated game 3D.
- Choose representation per part by viewpoint: illustration for documents that are read, sprite only if players cannot circle it, mesh where parallax or contact matter.
- If the engine lacks a feature, build a stand-in and name what is missing; never invent a setting.
- Never drop a requested effect silently for cost; scale it with detail and say so.

## Composition

- One focal feature, supporting shapes, quiet space. Switch off the busiest layer; if nothing is missed, leave it off.
- A shape reads as a flat silhouette at thumbnail size (about 64 px). If identity needs decals, the big forms are wrong.

## Light

- One motivated key, then pools. Switch each light off alone to see its job.
- Keep real ratios: noon about 100000 lux, overcast 10000; an 800 lm bulb gives about 64 lux at 1 m. State any compression for style.
- Local lights have visible sources and glowing fixtures cast light. Tungsten about 2700 K, daylight 6500 K.
- Use bounce light counted once, not a constant ambient floor. Recolouring a wall should tint nearby shade. Moving things use the same indirect data.
- Do not brighten or darken a room to hide a missing return or an unclear cue; fix geometry, timing or contrast.
- Darkness is fine if play works both ways in: time when the step and the sign become readable against the first input.
- At the brightest moment of a flash or sweep, reflections still read apart from signals, and bloom eats neither cue nor prompt.
- Rim or character-only light vanishes behind walls.
- Bake only fixed geometry, on non-overlapping UVs; confirm with a numbered grid that the game reads that set.

## Shadows and occlusion

- Fix scale, normals, coplanar faces and thin blockers first. Raise bias until acne stops, and stop before light shows under feet.
- Tight contact, soft far edges. Never change collision to change a shadow.
- Tiny blades and thin glazing need not cast; frames and trunks do. Distant fine casters get simpler shadows; clear glass casts no solid block.
- Occlusion darkens indirect light only. A baked contact patch releases when the part or foot lifts.
- Attack each layer: toggle it, move the occluder out of frame, move sun and part. A shadow that stays, swims or triples is that layer's bug.
- Rebake static occlusion after assembly changes; never bake it into creases that move.

## Materials

- Colour and emission are sRGB; normal, height, occlusion, roughness and metal are linear. glTF packs occlusion, roughness, metal in R, G, B.
- No baked sun, highlights or deep shadow in colour maps.
- Paint is not metal. Set roughness by how wide the highlight should be. Emission only for real sources.
- Every wear mark has a cause (handling, rubbing, drainage, heat) driving colour, roughness and normal together. Wetness is local and judged against dry.
- Translucency only for thin things, driven by real light behind them.
- Sweep the light with the eye still, then move the eye with the light still: highlights travel, pigment stays.
- Brushed grain rotates with its part and survives mirrored UVs.
- Vary surface or air (dirt or mist) per comparison, not both.
- Detail too fine to resolve goes into roughness, not resolution; avoid negative mip bias. Sparkling fibres get softer relief.
- Parallax or fake relief is off by default: flat, fixed, unhandled, rigid tiling surfaces only, with visible gain and measured saving. It adds no silhouette, depth or collision; reject sliding or torn edges.
- Tiling textures: check opposite edges, repeats at 1/2, 1/3 and 1/4 offsets, and 2x, 4x, 8x downscales; wrap when deriving normals from height.

## Image and motion

- Tonemap once, keep HDR linear until then, bloom only above white, HUD outside the chain.
- Auto exposure: `clamp(0.18 / luminance, 0.25, 4.0)`, 0.35 s to brighter, 1.2 s to darker. Signs and threats stay readable.
- Judge aliasing in motion: pan, stop, reveal, teleport. Filter procedural patterns by pixel footprint and fade to their average.
- Temporal anti-aliasing needs jitter, reprojection, rejection and reset on cuts; lacking any, filter spatially.

## Sweep for giveaways

Floating, sinking, gaps, clipping, z-fighting, faceting, pinching, stretched or repeating textures, bare primitives, plastic metal, missing contact shadows, sliding feet, popping. Fix whatever gives the view away first.
