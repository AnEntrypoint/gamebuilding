# Look

**Bottom line: fix a route from the player's eye, then improve in this order: scale and data, direct light, bounce, shadows, surfaces, film, stability.**

## Method

- Fix views before changing anything: first frame, worst shadow seam, grazing close-up, a moving subject, a bright-to-dark crossing, the busiest moment. Record position, direction, field of view, time, device.
- Capture before and after, still and moving, desktop and phone, with exposure locked for material comparisons.
- Name the expected difference and one region that must not change.
- Keep the art direction, intended darkness, silhouettes, UI, collisions and camera. Do not turn a flat illustrated game 3D.

## Composition and form

- One focal feature, supporting shapes, quiet space. Switch off the busiest layer; if nothing is missed, leave it off.
- A shape must read as a flat silhouette at thumbnail size (about 64 px). If identity needs decals, the big forms are wrong.
- Design from use and load: how is it made, held, attached, moved, worn?

## Light

- One motivated key, then pools. Switch each light off alone to see what it does.
- Keep real ratios: noon about 100000 lux, overcast 10000; an 800 lm bulb gives about 64 lux at 1 m and 16 at 2 m. If you compress ratios for style, say so.
- Every local light has a visible source and every glowing fixture casts light. Tungsten about 2700 K, daylight 6500 K.
- Use bounce light, not a constant ambient floor, and count it once. Sealed rooms stay dark. Test: recolour a wall and nearby shade should follow.
- Light moving things from the same indirect data as the room.
- Bake only fixed geometry, on its own non-overlapping UVs, and confirm with a numbered grid that the game reads that set.

## Shadows and occlusion

- Fix scale, normals, coplanar faces and thin blockers before touching bias. Then raise bias until acne stops.
- Aim for tight contact and soft far edges. Never change collision to change a shadow.
- Occlusion darkens indirect light only, never emission, HUD or the final image.

## Materials

- Colour and emission are sRGB; normal, height, occlusion, roughness and metal are linear. glTF packs occlusion, roughness, metal in R, G, B.
- No baked sun, highlights or deep shadow in colour maps.
- Paint is not metal. Set roughness by how wide the highlight should be. Emission only for real sources.
- Every wear mark has a cause (handling, rubbing, drainage, heat) driving colour, roughness and normal together.
- Add translucency only for thin things (leaves, fabric, wax, skin), driven by real light behind them.

## Image and motion

- Tonemap exactly once, keep HDR linear until then, bloom only above white, HUD outside the chain.
- Auto exposure start: `clamp(0.18 / luminance, 0.25, 4.0)`, adapting in 0.35 s brighter and 1.2 s darker. Signs and threats stay readable.
- Judge aliasing in motion: pan, stop, reveal, teleport.
- Filter procedural patterns by pixel footprint and fade to their average before they shimmer.
- Temporal anti-aliasing needs jitter, reprojection, rejection and history reset on cuts. Without all of them, filter spatially.

## Giveaways to sweep for

Floating, sinking, gaps, clipping, z-fighting, faceting, pinching, stretched textures, bare primitives, plastic-looking metal, missing contact shadows, sliding feet, popping, visible tiling.

Ask of each view: what gives it away first? Fix that before anything else. For a second opinion, give a fresh reviewer the brief and pictures only.
