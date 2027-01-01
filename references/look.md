# Look

Light, shadow, materials and the final image, in the order that pays off.

**Bottom line: fix views from the player's eye, then improve in order: scale and data, direct light, bounce, shadows, surfaces, film, stability.**

Numbers here are unmeasured starting points.

## Method

- Fix views before changing anything: first frame, worst shadow seam, grazing close-up, moving subject, bright-to-dark crossing, busiest moment. Lock exposure for material comparisons; capture still and moving, desktop and phone.
- Record position, direction, field of view, weather, time, state and device for each view, so it can be repeated. Recheck the same views after every stage.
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
- Keep real ratios: noon about 100000 lux, overcast 10000; an 800 lm bulb gives about 64 lux at 1 m and 16 at 2 m. State any compression for style.
- Local lights have visible sources and glowing fixtures cast light. Tungsten about 2700 K, daylight 6500 K.
- Use bounce light counted once, not a constant ambient floor. Recolouring a wall should tint nearby shade. Moving things use the same indirect data.
- Do not brighten or darken a room to hide a missing return or an unclear cue; fix geometry, timing or contrast.
- Darkness is fine if play works both ways in: time when the step and the sign become readable against the first input.
- At the brightest moment of a flash or sweep, reflections still read apart from signals, and bloom eats neither cue nor prompt.
- Rim or character-only light vanishes behind walls.
- Bake only fixed geometry, on non-overlapping UVs; confirm with a numbered grid that the game reads that set.
- Your own bakes hold indirect light only, with direct and colour off. Start at 256 samples and double until nothing changes, keep HDR and its scale, and redo them after geometry or time-of-day changes.
- "Too dark on a phone": the step's edge must read in the picture at thumbnail size and in greyscale at half brightness. Lift it with a local lamp that has a source or with a lighter nosing, not exposure or ambient, and call it unproven until someone has seen it on a real phone.

## Shadows and occlusion

- Fix scale, normals, coplanar faces and thin blockers first. Raise bias until acne stops, and stop before light shows under feet.
- Tight contact, soft far edges. Never change collision to change a shadow.
- Tiny blades and thin glazing need not cast; frames and trunks do. Distant fine casters get simpler shadows; clear glass casts no solid block.
- Occlusion darkens indirect light only. A baked contact patch releases when the part or foot lifts.
- Your own shadow maps: a small depth bias plus a slope-scaled normal offset in texels, filtered wider as the blocker gets further away.
- Screen-space occlusion rejects sky, off-screen samples and depth breaks. Screen-space contact shadows accept only thin, consistent hits and fade at edges and distance.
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
- Where UV seams show in layered wear, use triplanar mapping and reorient the normals before blending. Against sparkle, average decoded normals before normalising and turn the lost length into roughness.
- Frosted glass samples a separate background capture with depth rejection, never the target being drawn.
- Vary surface or air (dirt or mist) per comparison, not both.
- Detail too fine to resolve goes into roughness, not resolution; avoid negative mip bias. Sparkling fibres get softer relief.
- Parallax or fake relief is off by default: flat, fixed, unhandled, rigid tiling surfaces only, with visible gain and measured saving. It adds no silhouette, depth or collision; reject sliding or torn edges.
- Tiling textures: check opposite edges, repeats at 1/2, 1/3 and 1/4 offsets, and 2x, 4x, 8x downscales; wrap when deriving normals from height.

## Image and motion

- Tonemap once, keep HDR linear until then, bloom only above white, HUD outside the chain.
- Auto exposure: `clamp(0.18 / luminance, 0.25, 4.0)`, 0.35 s to brighter, 1.2 s to darker. Signs and threats stay readable.
- Judge aliasing in motion: pan, stop, reveal, teleport. Filter procedural patterns by pixel footprint and fade to their average.
- Temporal anti-aliasing needs jitter, reprojection, rejection and reset on cuts; lacking any, filter spatially. It also needs the previous transforms of moving things, neighbourhood clamping and care with transparency.

## Sweep for giveaways

Floating, sinking, gaps, clipping, z-fighting, faceting, pinching, stretched or repeating textures, bare primitives, plastic metal, missing contact shadows, sliding feet, popping. Fix whatever gives the view away first.

## The 24 checks

Go through all of them. Each says what shows it is wrong, how to build it, what proves it, and what to use when the engine or the cost refuses. Leave one out only when its subject is absent, never for cost.

1. **Bounce.** Wrong: a shaded white face beside a red wall stays neutral, or a sealed room glows. Build: indirect light with a sky that excludes the sun disc, sampled once beside direct light, no constant floor; seal gaps with real thickness. Proof: recolour the wall, nearby shade follows, closed rooms do not. Stand-in: local directional fill sampled by movers.
2. **Fixed against moving.** Wrong: stable architecture loses fine indirect edges or relights needlessly. Build: bake only the fixed indirect share on non-overlapping UVs, confirm with a numbered grid that the game reads that set, leave direct light, movers and specular live. Proof: seams, corners and a moving shadow, no doubled energy. Stand-in: native bounce; never call it a bake.
3. **Movers.** Wrong: a character looks pasted over a warm room. Build: light movers from the same bounce as the room, denser samples at doors, never through walls. Proof: cross a threshold slowly and fast, colour changes gradually. Stand-in: blend room colour by distance to the doorway.
4. **Sources.** Wrong: flat light, or light cutting into the next room. Build: one directional sun; a local lamp at each fixture (point or spot), finite range, shadows on keys. Proof: each off alone removes only its pool. Stand-in: shorter ranges, fewer shadowed pools.
5. **Scale.** Wrong: a bulb outshines noon. Build: lux and lumens as references, not field values; fit one common lamp scale against an 18% grey card with exposure locked. Proof: the card at 1 m and 2 m, daylight against shade. Stand-in: keep relative stops and label the compression.
6. **Practicals.** Wrong: a pool with no source, or a dead fixture that shines. Build: every local source has a bulb, shade, screen or window; drive emission and lamp together; keep the emitter clear of its housing. Proof: from behind and switched off. Stand-in: emissive-only distant fixtures.
7. **Area sources.** Wrong: a window paints a pinprick on polished metal. Build: size the lamp to the window or strip; for one hero highlight integrate a few samples over the panel, replacing that lobe, not adding. Proof: orbit a curved surface, the band stretches with the panel. Stand-in: one broad lamp and a softened reflected mask.
8. **Shadow edges.** Wrong: detached, speckled or swimming shadows. Build: fix coplanar faces, normals, scale and thin blockers first; tune sun angle and lamp size. Proof: feet and distant rails at grazing sun. Stand-in: native softness plus local contact shading.
9. **Casters.** Wrong: grass sparkles in shadow or glass blacks out a room. Build: thin blades and glazing cast none, frames and trunks keep casting, distant fine casters get simpler ones; never touch collision. Proof: daylight enters, mullions still anchor. Stand-in: simpler distant casters.
10. **Occlusion.** Wrong: corners float, or black halos follow outlines. Build: prefer what the engine has; else short distance probes along the normal or cavity maps on indirect light only, never HUD or emission. Proof: seams deepen, flat walls do not.
11. **Contact.** Wrong: a heel floats. Build: a short trace toward the key light, never darkening a full shadow twice; check foot placement first; a baked patch releases when the part lifts. Proof: lift it, the contact opens into a gap. Stand-in: grounding at real footfalls only.
12. **Temporal.** Wrong: slow pans crawl or trail. Build: check existing smoothing first; a temporal resolve needs jitter, motion vectors, rejection and history reset on cuts and teleports. Proof: pan, stop, reveal, teleport. Stand-in: spatial edge filtering, mip-safe normals.
13. **Materials.** Wrong: everything looks like painted plastic. Build: PBR surfaces at real scale; separate bare metal from paint; a clear coat is a second smoother layer about 4% head-on taking that share from the base. Proof: rake a light across chipped paint. Stand-in: vary roughness by coat mask.
14. **Source data.** Wrong: washed-out maps, inverted grooves, metal-like roughness. Build: colour and emissive sRGB converted once; normal, height, occlusion, roughness, metal linear. Proof: a half-grey sRGB swatch reads about 0.214 linear; view each channel alone.
15. **Cavities.** Wrong: rough cracks mirror the sky, or are black even under a lamp. Build: weaken only indirect diffuse and indirect specular by cavity, keep direct highlights, do not stack occlusion terms. Proof: a bright sky crosses a recess, the rim catches it.
16. **Thin scatter.** Wrong: backlit leaves die black or skin glows in a sealed room. Build: mask by thickness and material, add tinted light from the far side only where real light arrives. Proof: swap front and back light. Stand-in: two-sided wrap or a translucent tint.
17. **Relief.** Wrong: close brick reads flat. Build: normals first; parallax only with a real height field, 6 to 18 steps (more at grazing), the same shifted UV for every map, faded at grazing angles, borders and distance. Proof: slide past mortar, no swimming or edge holes. Stand-in: model the depth that shows in the silhouette.
18. **Grain.** Wrong: brushed metal shows round plastic glints. Build: a tangent along the brush, different roughness along and across it, only under a brushed mask; it survives mirrored UVs. Proof: turn the part 90 degrees, the streak follows. Stand-in: directional micro-normal and softer highlight.
19. **Sparkle.** Wrong: distant curves shimmer in a slow strafe. Build: mip-filtered maps, turn lost normal variance into roughness, fade subpixel detail, no negative mip bias. Proof: compare consecutive moving frames; near texture survives.
20. **Wear.** Wrong: walls repeat, rain looks like a tint. Build: world-scale stains, local decals, dust on sheltered tops, runoff under sills, polish on handles, glossy water in hollows, anchored to the part on movers, no coplanar overlays. Proof: near, far and moving, no sliding or z-fighting.
21. **Hero.** Wrong: the character merges into the background. Build: a per-object mask in the shared lighting, a faint rim tied to real backlight, gone behind walls. Proof: on and off at fixed exposure with a second character. Stand-in: clothing roughness and background contrast.
22. **Film.** Wrong: windows clip, glow erases texture, blacks fog. Build: one tonemap; remove any other tone curve in sky, haze and materials; a soft shoulder (start: scale RGB by `1/(1+peak)`); bloom only above white. Proof: grey ramp, saturated lights and dark folds stay ordered.
23. **Eye.** Wrong: leaving a tunnel blinds, a spark pumps the picture. Build: the auto exposure start above, bounds fitted to the route. Proof: walk both ways, signs and threats stay readable.
24. **Budget.** Wrong: the busiest view hitches or the phone loses the key light. Build: scale reads, steps and passes with a detail setting; drop spare shadow overlap, taps, resolution and distant relief first. Proof: the same crowded route cold and settled on desktop and phone; unmeasured hardware is said to be unmeasured.

---

An agent follows the same rules from [SKILL.md](../SKILL.md), section 9, and does not need to read this page too.
