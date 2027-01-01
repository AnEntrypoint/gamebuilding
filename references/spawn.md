# Spawn guide

**Bottom line: a Spawn 7 game is typed, synced fields on things, plus JavaScript and WGSL on a WebGPU canvas. No DOM, WebGL, `navigator.gpu` or 2D context on that canvas. Decide for every line whether it is the world's or one player's, prove changes by playing, and read `spawn ref` before using an API.**

Read with [the skill](../SKILL.md). Checked against the manual on 2027-01-01; where they differ, `spawn ref` wins. **[seen]** = observed in a game, not in the manual. **[unconfirmed]** = not verified. Numbers not from the manual are unmeasured starting points. The code samples are shapes to adapt: run `spawn preview --check` on yours.

## Find your part

| Doing | Section |
|---|---|
| first time in a project | Start, Files |
| any code | A thing and its mesh, Data, Who runs a line |
| rules, buttons, HUD | Rules and input |
| saves, scores, money, rooms | Saves, time, people |
| models and movement | Models and mechanisms, Characters and motion |
| physics, sound, effects, terrain | Physics, sound, effects |
| light and image | Light, The 24 light checks |
| files from generators | Assets and spending |
| checking and publishing | Test and ship |
| something odd | Traps |

## Start

- Client: `bun add -g https://www.spawn.co/agent/spawnco-client.tgz`, then `spawn login`. Never print the token.
- Read the clone's `AGENTS.md` and the platform-generated `architecture.txt` (roots, shared files, ownership, flows, behaviour families, probable orphans, migration notes); the clone's `CLAUDE.md` points at `AGENTS.md`. Run `spawn connect` once a session (the person can talk to you in the game) and `spawn doing "<task>"` on each new task.
- `spawn ref ls`, `spawn ref read <topic>`, `spawn ref grep -F <name>`. Read `properties who-runs-a-line globals input` first, then what the task needs (`modeling boxes drawing sound physics screens server assets`).
- `spawn todos list` (`--done` for finished ones) reads the world's notes, which are the queue. Read the whole queue, attempted items included, and reuse existing note ids. Pin a moving part with its pose, a performance note at the player's expensive view.
- `spawn starter board | studio | flat | empty | meadow` (2D saved board, orbit a model, shared 2D, custom view, walkable 3D) replaces only an unedited starter.
- Savi in the room runs the same verbs under her own names; use a verb only if your tools have it, and say what you could not run.

## Files

| File | Meaning |
|---|---|
| `world.yml` | `tools: [a, b, lib/sound]` in run order |
| `name.yml` | each named block is a thing: `property: value`; `per: player` gives one per player, kept across rooms |
| `name.js` | the property `name`: `schema`, and as needed `starts`, `local`, `step(t,dt)`, `mesh`, `shader` |
| `folder/name.js` | property `folder/name`, written with the folder in every `having`, `near` and `t["folder/name"]` |
| `folder/part.yml` | its tools see only things with a `folder/` property |
| `world.config.yaml` | name, description, achievements, leaderboards, sales, settings |

A tool's `step(dt)` runs once; a property's `step(t,dt)` runs per thing that has it, including unlisted property files **[seen]**. A property with `schema` and `mesh` draws with no tools entry. `import("./more.js")` loads late code without delaying first play; keep rules and effects in separate modules.

Ready parts live in `lib/...`. `spawn eject lib/<name>` only to edit one; your copy overrides the library.

## A thing and its mesh

`marker.yml`:

```yaml
amber:
  at: [1, -0.55, 1.6, -3]
  size: [0.8, 1, 0.8]
  color: [0.76, 0.17, 55]
  passable: true
  marker: true
```

`marker.js`:

```js
import { build, material } from "lib/mesh"
export { attributes } from "lib/mesh"
export const schema = "bool"
export const shader = material()
export const bounds = 1
export function mesh(m) {
  build(m, g => {
    g.flat()
    g.roughness(.22)
    g.lathe([[0, .46], [.46, .08], [.46, 0], [0, -.5]], 8)
  })
}
```

`at` is `[space, x, y, z]` in metres, Y up, spaces from 1; space 0 is the screen in device pixels. `size` is `[x, y, z]`, a model's foot on `at`, its front facing -z. `color` is `[lightness, chroma, hue]`. Drawn solids collide by their shape; `passable: true` for decoration.

## Data

- Types: `"f32"`, clamped `"u8"`..`"u32"` and `"i8"`..`"i32"`, `"bool"`, `"vec2f"`/`"vec3f"`/`"vec4f"`, `"quat"`, enum list, `"text"`, `"time"`, `"player"`, `"thing"`, `"position"`, `"type[n]"`, `"type[]"`, `"range"`.
- Built in: `player at size rotation color velocity ends wind camera`. Rotation 0 faces -z.
- `having("a","b")`, `changed("a")`, `near(t,reach,"a")` (one space only), `gone("a")`, `spawn({...})`, `destroy(t)`. `t.a = {}` adds a property from the next step. A loop may see other things as they were when it started.

## Who runs a line

- Reads nothing of this device: a **world rule**, run once by the writer of the loop's thing (over players, each player's own).
- Reads `me`, input, `pointer`, `canvas` or `mainCamera`: **this player's act**. One such read inside a world rule silently turns it into that.
- Shared state is fields of things. `=` makes a thing that player's until it rests, so give each player their own. `+=` and `-=` add across players: use them for counters and damage.
- `local = [field]` is never sent; `local = true` makes the thing this device's. `t.anything = v`, undeclared, is local scratch.
- `export const server = true` in a property file: only the room's device writes it. Use it for secrets and judging wins. A player act reaches it only inside a loop over it, with numbers it read.
- Treat any non-server field a player can act on as forgeable **[unconfirmed]**.

`score.js`, on a thing with `score: {}`:

```js
export const server = true
export const schema = { best: "u32" }
export function step(t) {
  let top = t.score.best
  for (const b of having("bell")) top = Math.max(top, b.bell.rings)
  t.score.best = top
}
```

## Rules and input

`you.yml` gives each player a thing:

```yaml
you:
  per: player
  use: {}
  avatar: {}
```

`use.js`:

```js
export const schema = { ring: "button" }
export const starts = { ring: ["KeyE", "PadX"] }
```

A thing `brass: { at: [1, 0, 1, -4], size: [0.6, 0.6, 0.6], bell: true, marker: true }` in `bell.yml`, and `bell.js` listed in `world.yml` tools. The rule is gated to this player, counts with `+=` so two players add up, and plays the sound for everyone who sees the count change:

```js
import { sound } from "lib/sound"
export const schema = { rings: "u32", heard: "u32" }
export function step() {
  for (const t of having("bell", "at")) {
    for (const o of near(t, 1.5, "use")) {
      if (o.player === me && o.use.ring.pressed) t.bell.rings += 1
    }
    if (t.bell.rings !== t.heard) {
      t.heard = t.bell.rings
      sound("cdn/sfx-bell.mp3", t, { gain: .6 })
    }
  }
}
```

A touch button (`hud.js`, listed in `tools`):

```js
import { fit } from "lib/boxes/fit"
let button
export function step() {
  if (!me) return
  const { w, h, px, put } = fit()
  button ||= spawn({ text: "Ring", press: {} })
  put(button, w / 2, h - 90 * px, "max-content", "48px", "padding:0 1em;z-index:5;background:#223;border-radius:12px", "16px")
  if (button.press.pressed) for (const t of having("bell")) t.bell.rings += 1
}
```

- Inputs are fields: `stick` (`.right .forward`), `button` (`.held .pressed .released .time`), `aim` (`.turn .tilt`: assign, never add; `.locked=false` to drag UI). Remote inputs read 0: gate input and HUD on `t.player === me`.
- Keys are `KeyboardEvent` codes, `Mouse0`..`Mouse4`, `Pad...`, up to 4 a button. Tab and F3 are Spawn's.
- UI is boxes: `spawn({style, text, children, press:{}, scroll:{}})`, with `fit()`, `put`, `box`, `art` from `lib/boxes/fit`. Destroy a box you drop: one only removed from `children` lives on unseen.
- `pointer.thing` and `.at` lag 1 to 2 frames: keep reading while held.
- Phone: move stick is a ring lower left; buttons 48 px or more, lower right, inside `env(safe-area-inset-*)`, shown only while `pointer.touch`, right plus width under 160 px, main act largest; the player has the middle third, words the top. An invisible box over a button eats presses unless `pointer-events: none`.
- Avoid `canvas.cutouts`. Respect `me.reduceMotion`, `me.reduceFlashing`, `me.invertY`, `me.lookSensitivity`, `me.fov`. Label controls at 16 px.
- Keep the player's avatar with `per: player`, `avatar: {}` and no `person`. In first person keep `walk`, `eye`, `follow`, `pad`; `at.y` is the capsule's centre. Nothing sounds before a press.
- A snag or "cannot walk there" may be code that writes a player's `at`, not the drawn shape: grep for who writes `.at` near it. To find a named thing, grep the `.yml` files and `spawn({` in the `.js` files; many things are spawned from code.

## Saves, time, people

- Rooms keep their fields. `per: player` keeps up to 4 MB per player; `private: true` hides it.
- Leaderboards, money, trades: `job = { sql }` with tables in `database.sql`, both sides of a trade in one atomic job. Inspect with `spawn game_db` (live is read only).
- `room.reset()` resets world time and changes, never player saves. Reset match stats on `room.name` or round change.
- Changing a saved field's meaning breaks saves: add a field.
- `time.now` is world time and stops in empty rooms, as do world rules. `on("frame", (now,dt))` is device time. `Date` is UTC except inside `on("frame")`; use it for earnings while away.
- `t.p.x += rate * dt` computes the same everywhere. `Math.random()` gives the same numbers on every device; for secret or per-player chance use `crypto.getRandomValues` in one writer.
- Anyone with the link is in at once: design for late joiners and crowds (`room.maxPlayers`, `room.join(name)`, `room.solo`, `room.spectating`).
- Another player's text reads `""` until moderation passes, `"…"` if refused. Read it each step, never cache it. Chat is `on("chat")`, which you draw, and `chat.say` at a press. Invites: `open("spawn:...")`, `me.friends`.

## Models and mechanisms

- Most things are procedural: a `mesh` in a `.js`, not a `.glb`. `mesh(m, lod, thing)` is built once per value of the thing's field, not each frame. To move parts (a folding gate), spawn each bar or panel as its own thing and move its `at` and `rotation` in `step`, or move vertices in the shader; set `bounds` to cover every pose.
- A mesh with its own shader and no `bounds` is drawn into every camera and shadow pass; `export const bounds` or `toWorld` fixes it (a compile Note). A mesh without `at` draws once per camera.
- Writing `at` passes through solids: for a moving barrier use `passable: true` and block in the movement code, or `physics/body` with `kinematic`.
- Up close 1M triangles are available; spend them on what is seen. `build(m, g => ...)` handles `m.lod` (1 is finest). On `g`: `box(min,max,bevel)`, `hull(points)`, `extrude(xyOutline,depth,bevel,holes)`, `lathe([[r,y],...],n)`, `tube(path,r,n,closed)`, `parametric((u,v)=>point,nu,nv)`, `sphere(at,r,n)`, `cylinder(from,to,r,rTo,n)`, `torus(at,axis,r,tube,n)`, `color()`, `roughness()`, `metalness()`, `emissive(color,power)`, `surface(name,meters)`, `texture(name)`, `smooth()` / `flat()`, `save() translate() rotate() scale() restore()`, and `g.n` for the triangle count.

```js
import { build, material } from "lib/mesh"
export { attributes } from "lib/mesh"
export const schema = "bool"
export const shader = material()
export const bounds = 3
export function mesh(m) {
  build(m, g => {
    g.surface("steel", 1).color("#fff").metalness(1).roughness(.35)
    g.box([-.5, 0, -.03], [-.42, 2, .03], .008)
    g.box([.42, 0, -.03], [.5, 2, .03], .008)
    for (let y = .25; y < 2; y += .25) g.cylinder([-.42, y, 0], [.42, y, 0], .015)
    g.surface(null).metalness(0).roughness(.5).color("#e8b923").box([-.06, .95, .03], [.06, 1.05, .08], .01)
  })
}
```

- Smooth organic forms: `lib/mesh/sculpt` `sculpt(g,(x,y,z)=>distance,min,max,step,paint?)`, inside is below 0, `blend(a,b,r)` fuses, `Math.max(a,-b)` cuts. Smooth profiles for lathe and tube: `sample(points,n,closed)` from `lib/curve`. Baked occlusion: `shade(g)` from `lib/mesh/shade`. Trees: `tree(g,{trunk,crown,leaf,rise,seed})` with `textures=leaves` from `lib/mesh/trees`.
- Repeat with `m.instance(a_mesh,x,y,z,turn,size)`; change tint in the shader, never by rebuilding geometry. Give distant detail a `lod` and animated poses `bounds`. Export a moving part as its own mesh.
- Painted detail: draw on `OffscreenCanvas` and pass it in `textures={name:{source,surface,meters}}`; `recolor` keeps grain under the ink, `wear:.25` ages it. For phones use `material(surfaces,textures,0)` for opaque art and `.5` for cutouts.
- A 3D-first stand to judge one model: `spawn starter studio` then edit `subject.js`, only in an untouched project.
- Cheaper procedural model: read `g.n` per `m.lod` before and after, lower segment counts, drop hidden faces, share copies with `m.instance`, count its lamps and shadow casters. A shared mesh changes every copy; a new variant is a new mesh property on a new thing, at no cost.
- An imported `.glb`: `spawn upload` it; `size.y` sets its height, foot on `at`, front -z; check horizontal bounds. Version a redesign as a new file and swap the reference; keep the thing, its transform and its logic.
- Judge it in a play: `await look(name, thing, meters)` gives front, right, back and top-front. A preview's wire view may show only the rest shape and its clip cycle may normalise time, so verify motion in the build. To pick an overlapping part, look obliquely and confirm it from behind.

## Characters and motion

- `motion/move: {x,y,z}` walks, swims and lands; `motion/parts: {legs,arms,wings,neck,tail,...}` builds a body from numbers.
- From `lib/motion`: `rig(name,bones,how)`, `motion(rig,name,seconds,fn,{loop})`, `play(thing,motion,{fade,rate})`, `pose`, `limp`, `knock`, `hand(thing,side,held)`.
- Imported clips: `export const model = "cdn/model-<what>.glb"` with `lib/motion/stored` `stored(model)`. Wearables: `avatar: {}` with `worn` items.
- Vehicles: one dynamic body, a ray per wheel, impulses not written speeds. Crowds: `way/walks`, `lib/way`. LLM jobs take seconds: draw the wait.

## Physics, sound, effects

- Add `lib/physics` to `world.yml` and `physics/body: {}` on movers only; a drawn solid needs none. `shape`, `mass`, `friction`, `restitution`, `fixed`, `kinematic` (your code moves it), `afloat`, `toughness`.

```yaml
crate:
  at: [1, 1.5, 3, -4]
  size: [0.8, 0.8, 0.8]
  marker: true
  physics/body: {}
```

- `physics/joint: { kind, a, b }` with kind `ball hinge fixed rope spring wheel slider`, plus `axis min max speed force`. `contacts` from `lib/physics` gives new touches; `raycast(origin, direction, far, ignore)` from `lib/ray`; `inside(place)` finds what is in a zone. Damage, weapons and triggers are your code. A door turns about its edge, not its middle. `motion/move` stops at solids.
- Sound: `lib/sound` in tools, `sound(name, where, {gain, rate, loop, group})`; one music at a time; only samples take `rate`. Put sounds on things: with `lib/sdf`, walls and rooms shape them. Name a sound by what a microphone hears: "low", "warm", "soft" or "hum" cost highs and can be silent on a phone.
- Particles: `fx/effects.js` exporting `effects`, or `import {flame,dustpuffBurst} from "lib/fx/particles"`, then `fx/emit: {kind: flame}` on a thing with `at`.
- Terrain `lib/land` with `land/ground.js`; water `lib/water` with `water/body: {}`.
- `lib/land`: `column(x,z)`, `land(x,y,z,column,cell,space)` (metres into solid, negative in air), `voxel`, `top`, `lies`, `landLies(c)` for per-pixel cost, `where`, `across`, `moves`, `matter`, `dye`, `surfaces`, `chunkSize` (finest cells are `chunkSize/8`), `lodBias`, `props(m,lod,chunk)`, `textures`/`shader` from `lib/land/meadow` (`meadow(dye)`, `grass(g,stem)`, `daisy(g,stem,petal,heart)`).
- `lib/geometry` in tools, `geometry/scatter.js`: `export const scatter = { name: { mesh, spacing, where, size, hue, light, align, sway, period, passable } }`. `mesh` is a builder, a model, `[file,size,thing]` or a list; `spacing` is in metres; `where(x,y,z,up,lies,deep,space)` returns 0–1 or `{ density, size, hue, light, rotation, mesh, y }`; `sway` is of height; `passable` lets leaves and stems through unless said otherwise. A `geometry/far: "name"` thing can draw a far mesh; `geometryGround(color, at)` draws ground.
- Many movers: `T = struct({...})`, `T.list(n)`, `+=` on vector row fields.

## Light

`world.yml` tools: `[lib/light, lib/sdf, lib/light/indirect, lib/tone]`. `lib/light` lights; `lib/sdf` adds shadows and, with `lib/light/indirect`, bounce; `lib/tone` tonemaps.

```yaml
sun:
  rotation: [-0.8, 0.6, 0]
  light/sun: { intensity: 1 }
porch:
  at: [1, 0, 2.4, -4]
  color: [0.85, 0.08, 70]
  light/lamp: { intensity: 1, range: 6 }
```

- White sun 1 fully lights a facing matte surface; a small lamp is similar at 1 m; dusk is 0 to 14 degrees; only values over white glow.
- `light/sun: { intensity, angle }`, one sun. `light/lamp: { intensity, range, angle, castShadow, steady }`: angle a full cone in radians along local -z, 0 for omni; size an area light to its window or strip; flicker per lamp in `step`, `steady` is the base for bounce; `castShadow: false` for fill. `light/flat: true` gives 2D light and shadows.
- `lib/light/now`: set `dear.benchmark = Infinity` for full light on weak GPUs.
- `fn sky` draws the backdrop, `fn environment` lights matte paint and reflects in metal (roofs dim it; write windows there).
- Return `Lit(color, at, normal, roughness, metalness, emissive)` from `fragment` so it takes light, shadow and fog; a raw `vec4f` colour is unlit. `Lit.emissive` lights nearby. A lit return writes no custom depth **[unconfirmed]**. End `lit` with `fogged(lit, at)` or hide with `hidden(at)` where needed. Also `specular(at,n,roughness,f0)`, `reflection()` for mirrors, `sunlight`, `lamplight`, `ambient`, `fn environment` (feeds ambient and specular), `fn lamp(l: Lamp)`, `lampThing(l)`, `sunReach(at)`, `lightAt(at)`, `sunDirection()`, `sunColor()`, `sdfSeen(at,way)`.
- `lib/fog` (`fn fog(at)` rgb and loss per metre: 0.0001 haze, 0.1 cloud), `lib/atmosphere`, `lib/clouds`, `lib/sky`, `lib/light/shaft` `lightShaft(at,a,b,radius)`, `lib/tone` with `fn tonemap(color)`, `exposure`, `eyeSeconds`, `bloom`, `post`; `lib/tone/filmic` `aces(light)`; no tone curve inside `lit`.
- Lock exposure for a comparison by returning a constant from `fn exposure(luminance)`, then remove it.
- Use built-in materials before custom shaders; share any shader you need. Shader hooks: `vertex`, `fragment`, `keep`, `post`, `overlay`, `fn sky`, `fn environment`; passes via `export const passes`. WGSL names are shared across shader strings except per-part entries. `${fn}` puts a JS function into WGSL; read fields as `property_field(k)`. Keep derivatives in uniform control flow and take UV gradients before wrapping.
- Bake pixel work into static textures or a static `Pixel` pass.

## The 24 light checks

The wrong sign, proof and stand-in for each are in section 9 of [the skill](../SKILL.md). These are the Spawn means.

| Check | Build it with |
|---|---|
| 1 Bounce | `lib/light, lib/sdf, lib/light/indirect`; a sun-free sky in `fn environment`; `ambient(at,normal)` once beside `sunlight` and `lamplight` |
| 2 Fixed against moving | native bounce; a bake is made outside (second non-overlapping UV set, indirect only) and read by your shader |
| 3 Movers | the same `ambient` as the room |
| 4 Sources | `light/sun`; `light/lamp` per fixture, `angle`, finite `range`, `castShadow` for keys |
| 5 Scale | one common factor on lamp `intensity`, exposure locked |
| 6 Practicals | `emissive` and the lamp driven by one field; `steady` for flicker |
| 7 Area sources | lamp size set to the window or strip; extra samples in your shader |
| 8 Shadow edges | sun `angle`, lamp size |
| 9 Casters | a separate part with `fn castShadow(c: VertexOutput) -> bool { return false; }` |
| 10 Occlusion | `sdf` probes along the normal; `shade(g)` |
| 11 Contact | `sdfSeen` toward the key light, or depth in a later pass |
| 12 Temporal | a `temporal:` pass target |
| 13 Materials | free PBR surfaces and `surface(name,c,meters)` into `Lit` |
| 14 to 16 Source data, cavities, scatter | your `fragment` |
| 17 Relief, 18 Grain | your `fragment` |
| 19 Sparkle | mip-filtered textures; roughness in `fragment` |
| 20 Wear | world-space stains in `fragment`, `recolor` with `wear` |
| 21 Hero | a per-thing field read in the shared shader |
| 22 Film | `lib/tone`, one curve only |
| 23 Eye | `fn exposure(luminance: f32) -> f32 { return clamp(0.18 / max(luminance, 0.001), 0.25, 4.0); }` and `fn eyeSeconds(brighter: bool) -> f32 { return select(1.2, 0.35, brighter); }` |
| 24 Budget | `export const detailRange = [0.25, 1]`; scale by `camera.detail` |

## Assets and spending

- Names: `cdn/sfx-`, `cdn/music-...-loop.mp3`, `cdn/sprite-`, `cdn/texture-....png.pbr.json`, `cdn/model-....glb`. Free PBR surfaces: brass steel oak oak-parquet walnut stone brick iron bark gravel leather denim canvas fabric.
- A requested picture, voice, song or sound is a real file, never synthesized in code unless asked.
- Order: your own generator then `spawn upload <file>` (free), then a file already in the store, then `spawn make "<name>"`. `make` spends the person's Spoins: say the price (voice 1 to 10, sound 2 to 10, picture 3 to 10, texture 15 to 25, song 35 to 90, model 5 to 280, clip 60 to 250) and wait for yes.
- A push makes nothing. Make the file, check it exists, then name it in code: the manual and `spawn make --help` disagree on whether saving creates it.
- No binaries in git (SVG is fine). Database rows hold asset names only.

## Performance

- Measure with the F3 GPU panel (pass ms), `spawn here --devices` (real devices: fps, longest wait, start-up stages, thrown errors) and `spawn player f3 <player>` on the controlling device. F3 is view evidence; a portrait preview proves framing only. `gpu.benchmark` (WGSL `gpuBenchmark`) is a yardstick in ms per 1M pixels × 16 steps (about 5 on a Galaxy A51); NaN or ≤0 unknown.
- Scale cosmetic counts, shader steps and cosmetic physics by `camera.detail` / `detail`; area counts by detail squared; cosmetics are 0 at 0.25 and below. `export const detailRange = [least, most]` with `0 < least ≤ 1 ≤ most` (adaptive draws default `[0.25, 1]`; `least 1` cuts the last detail level). Never scale base visuals, hit tests, controls or rules.
- Scatter density and per-cell `mesh` choice belong in `where`; use `geometry/far` for distant stand-ins and `lod`/`lodBias` rather than paying near detail far away. Instance repeats, give `mesh` a `lod`, set `bounds`. Heavy pure work: `await f(inputs)` in an async step, or a Worker. Rebuild HUD on `changed` and `gone`.
- Phones are the limit: texture memory, `gpu.limits` (textures per stage, storage bindings **[seen]**), garbage pauses; `page.lowMemory` and `room.rejoin()` for long sessions. Check `gpu.features`, `import()` that path, keep a fallback.

## Test and ship

| Command | Runs | Note |
|---|---|---|
| `spawn preview --check` | compile your files | no browser; exit 1 on errors; read every Note line, they do not fail the run; only a Spawn 7 clone has `--check` |
| `spawn preview` | your unpushed files, private | needs a WebGPU browser |
| `spawn play < play.js` | the last push, alone, fresh | real input, `check()`, pictures; exit 1 on failure |
| `spawn play --room dev` | the last push, build room | others see you; 100 per 7 days |
| `spawn look --glass phone` | the last push | picture and thrown errors; 200 per 7 days; a drawn page, not a phone |
| `spawn here --devices` | real devices | fps, longest wait, start-up stages, errors |

`play` and `look` never test uncommitted edits: take the baseline with `play` before editing, and test unpushed edits in `spawn preview` (open its URL in a WebGPU browser). In preview, `__core.edges.drew` marks first draw and `__core.edges.whole > 0` loaded art. Browsers need a real GPU; headless Chromium on Linux needs `--enable-unsafe-webgpu --use-angle=vulkan --enable-features=Vulkan --disable-vulkan-surface`.

A play script is an async body. Write it to fail before the change and hold after it:

```js
if (!await clock.until(() => having("bell").length > 0, 15)) return "world not ready"
const bell = [...having("bell")][0]
const before = bell.bell.rings
await hand.tap("KeyE", 0.2)
await clock.wait(0.5)
check("ringing next to the bell counts one", bell.bell.rings === before + 1)
await look("bell", bell, 2)
```

A script can also `await hand.click(thing)`, `hand.down("KeyD")` / `hand.up("KeyD")`, `hand.finger(0).down(x, y)`, set `me.god = true`, and skip a cooldown by writing its field. `--glass desk|phone|phone-wide` picks the screen. A test must stand the player where the check needs them.

`look` takes no position. To judge a spot, stand there in a play and run it with `--glass phone` or `desk` **[unconfirmed]**:

```js
const mine = [...having("player", "at")].find(t => t.player === me)
me.god = true
mine.at = [1, 0, 1.6, -4]
await clock.wait(1)
await look("spot")
```

Shipping:

- `git pull --rebase`, then push `main`. It reloads the build room live, maybe with people in it, so check `spawn room` first and ask if people are there. Savi and the creator write there too.
- Read the push's `remote:` lines: faults are listed **but the push lands anyway**, and "no compile result yet" is not a pass. The commit's first line shows in the creator's chat, so say what changed for the player.
- A request for a change covers commit and push, never publish. `spawn publish --notes "what players will notice"` reaches players and needs the person's yes; then check `spawn here`.
- Undo and Redo cover room edits on this device only, are finite and may refuse over another builder's change. Keep a source checkpoint. A local preview, an applied room swap and a source edit are three states; say which you did. Keep a trial redesign as its own uniquely named property so shared copies stay untouched.

## In the builder **[unconfirmed]**

- Where the world keeps Notes, read them first, pin a finding on the affected instance with a camera on it, check the pin, never invent coordinates. Only the creator marks one done.
- A regular player's request gives no authority to edit.
- A missing add-on tool means a draft only; install or release nothing unasked. A tool that generates or shrinks models may swap live copies by itself: check the target count before submitting. Stopping it may only detach the swap, and the result can still arrive later.

## Traps

- A save reruns only changed statements: handlers, timers, sounds, spawned things, boxes and written fields survive. Reload fresh before believing a fix or a bug.
- World rules do not advance in an empty room.
- A JS module can arrive without its exports, shown only by a browser error: 1.7 MB failed, 0.66 MB worked; keep data modules near 0.5 MB **[seen]**.
- `files.bytes` cannot read an unpushed file in `preview` **[seen]**. `.md .txt .bin` load only if a line quotes the file or its folder.
- Preview showing UI but no models with 409 errors: run `--check`, restart preview **[seen]**.
- One-shot events need a scope (player, visit or round) and a way to rearm for testing. Paid or slow requests are numbered: check for an existing job before resubmitting, and skip ids saved receipts still use, since saves outlive room resets.
- Give each request its own approval object, not one shared mailbox. Never cache a partly synced snapshot.

## Not confirmed

How `preview` handles several tabs as players; module and upload size limits beyond those above.
