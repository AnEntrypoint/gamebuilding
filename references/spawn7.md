# Spawn 7

**Bottom line: a Spawn 7 game is typed, synced fields on "things", plus JavaScript and WGSL on a WebGPU canvas. No DOM, WebGL, `navigator.gpu` or 2D context on that canvas. Decide for every line whether it is the world's or one player's, prove changes by playing, and read `spawn ref` before using an API.**

Checked against the manual on 2026-12-31; where they differ, `spawn ref` wins. **[seen]** = observed in a game, not in the manual. **[unconfirmed]** = not verified. Numbers not from the manual are unmeasured starting points.

## Start

- Client: `bun add -g https://www.spawn.co/agent/spawnco-client.tgz`, then `spawn login`. Never print the token.
- Read the clone's `AGENTS.md`. Run `spawn connect` once a session (the person can talk to you in the game) and `spawn doing "<task>"` on each new task.
- `spawn ref`, `spawn ref read <topic>`, `spawn ref grep -F <name>`. Read `properties who-runs-a-line globals input` first, then what the task needs (`modeling boxes drawing sound physics screens server`).
- `spawn starter board | studio | flat | empty | meadow` (2D saved board, orbit a model, shared 2D, custom view, walkable 3D) replaces only an unedited starter.
- Prefer a `lib/...` part; `spawn eject lib/<name>` only to edit it, and your copy overrides the library.

## Files

- `world.yml`: `tools: [...]` in run order. `world.config.yaml`: name, description, achievements, leaderboards, sales, settings.
- `name.yml`: each named block is a thing, `property: value`. `per: player` gives one per player, kept across rooms.
- `name.js`: property `name`; exports `schema`, and as needed `starts`, `local`, `step(t,dt)`, `mesh`, `shader`.
- A tool's `step(dt)` runs once; a property's `step(t,dt)` runs per thing that has it, including unlisted property files **[seen]**.
- `folder/name.js` is property `folder/name`; a `folder/part.yml` tool sees only things with a `folder/` property.
- `import("./more.js")` loads late code without delaying first play. Keep rules and effects in separate modules.

## Data

- Types: `f32`, clamped `u8..u32`/`i8..i32`, `bool`, `vec2f/3f/4f`, `quat`, enum list, `text`, `time`, `player`, `thing`, `position`, `type[n]`, `type[]`, `range`.
- Built in: `player`, `at [space,x,y,z]`, `size`, `rotation`, `color [l,c,h]`, `velocity`, `ends`, `wind`, `camera`. Metres, Y up, spaces from 1, rotation 0 faces -z. Space 0 is the screen in device pixels.
- `having(...)`, `changed(...)`, `near(t,reach,prop)` (one space), `gone(prop)`, `spawn({...})`, `destroy(t)`.
- `t.a = {}` adds a property from the next step. A loop may see other things as they were when it started.

## Who runs a line

- Reads nothing of this device: a world rule, run once by the writer of the loop's thing (over players, each player's own).
- Reads `me`, input, `pointer`, `canvas` or `mainCamera`: this player's act. One such read inside a world rule silently turns it into that.
- Shared state is fields of things. `=` makes a thing that player's until it rests, so give each player their own; `+=` and `-=` add across players, for counters and damage.
- `local = [field]` is never sent; `local = true` makes the thing this device's. `t.anything = v`, undeclared, is local scratch.
- `export const server = true` in a property file: only the room's device writes it, for secrets and judging wins. A player act reaches it only inside a loop over it, with numbers it read.
- Treat any non-server field a player can act on as forgeable **[unconfirmed]**.

## Saves, time, people

- Rooms keep fields; `per: player` keeps up to 4 MB; `private: true` hides it.
- Leaderboards, money and trades: `job = { sql }` with tables in `database.sql`, both sides of a trade in one atomic job. Inspect with `spawn game_db` (live is read-only).
- `room.reset()` resets world time and changes, never player saves. Reset match stats on `room.name` or round change.
- Changing a saved field's meaning breaks saves; add a field.
- `time.now` is world time and stops in empty rooms, as do world rules. `on("frame", (now,dt))` is device time. `Date` is UTC except inside `on("frame")`; use it for earnings while away.
- `t.p.x += rate * dt` computes the same everywhere. `Math.random()` gives the same numbers on every device; for secret or per-player chance use `crypto.getRandomValues` in one writer.
- Anyone with the link is in at once: design for late joiners and crowds (`room.maxPlayers`, `room.join(name)`, `room.solo`, `room.spectating`).
- Another player's text reads `""` until moderation passes, `"…"` if refused. Reread each step; never cache.
- Chat: handle `on("chat")` and draw it; `chat.say` at a press. Invites: `open("spawn:...")`, `me.friends`.

## Input and UI

- Inputs are fields: `stick` (.right .forward), `button` (.held .pressed .released .time), `aim` (.turn .tilt: assign, never add; `.locked=false` to drag UI).
- Bind in `starts` with `KeyboardEvent` codes, `Mouse0..4`, `Pad...`, up to 4 a button. Tab and F3 are taken.
- Gate input and HUD on `t.player === me`; remote inputs read 0. `pointer.thing/.at` lag 1-2 frames, so keep reading while held.
- UI is boxes: `spawn({style, text, children, press:{}, scroll:{}})`, with `fit()`, `put`, `box`, `art` from `lib/boxes/fit`. Destroy dropped boxes; one only removed from `children` lives on unseen.
- Phone: move stick is a ring lower left; buttons 48 px or more, lower right, inside `env(safe-area-inset-*)`, shown only while `pointer.touch`. An invisible box over a button eats presses unless `pointer-events: none`.
- Avoid `canvas.cutouts`; respect `me.reduceMotion`, `me.reduceFlashing`, `me.invertY`, `me.lookSensitivity`, `me.fov`.
- First person: keep `walk`, `eye`, `follow`, `pad`; `at.y` is the capsule's centre. Nothing sounds before a press.

## Draw, move, sound

- `lib/mesh`: `build(m, g => ...)` + `material()`; box, lathe, extrude, tube, sphere, cylinder, `color`, `surface`, `texture`, `emissive`. Also `lib/mesh/sculpt`, `lib/curve`. Repeat with `m.instance`; change tint in the shader instead of rebuilding.
- A property with `schema` + `mesh` needs no tools entry. A mesh without `at` draws once per camera. Drawn solids collide by shape; `passable: true` for decoration.
- A model's `size.y` sets its height, foot on `at`, front -z; check its horizontal bounds.
- Prefer no custom shaders. Hooks: `vertex`, `fragment`, `keep`, `post`, `overlay`, `fn sky`, `fn environment`; passes via `export const passes`. WGSL names are shared across shader strings except per-part entries. `${fn}` puts a JS function into WGSL. Read fields as `property_field(k)`.
- Return lit colour through `lit`/`Lit`; a raw colour is unlit and skips shadow and fog, while the lit return writes no custom depth **[unconfirmed]**. Keep derivatives in uniform control flow and take UV gradients before wrapping.
- Bake pixel work into static textures or a static `Pixel` pass; draw text and art on `OffscreenCanvas`.
- Light with `lib/light` (+`lib/sdf`, `lib/light/indirect`) and `lib/tone`; sun 1 fully lights a matte face and only values over white glow. Also `lib/sky`, `atmosphere`, `clouds`, `fog`, `land`, `geometry`, `fx/particles`.
- Keep the player's avatar with `per: player`, `avatar: {}` and no `person`.
- `lib/physics` + `physics/body: {}` on movers only; joints, `contacts`, `raycast` from `lib/ray`. Damage, weapons and triggers are yours. Writing `at` passes through solids; `motion/move` stops.
- Characters: `motion/move`, `motion/parts`, `rig`/`motion`/`play`. Vehicles: one dynamic body, a ray per wheel, impulses not written speeds. Crowds: `way/walks`, `lib/way`. LLM jobs take seconds: draw the wait.
- `lib/sound` in tools: `sound(file, where, {gain, rate, loop, group})`. Put sounds on things (with `lib/sdf`, walls and rooms shape them); one music at a time. Name a sound by what a microphone hears: "low", "warm", "soft" or "hum" cost highs and can be silent on a phone.

## Assets

- `cdn/` names: `sfx-`, `music-...-loop.mp3`, `sprite-`, `texture-`, `model-`. Some PBR surfaces are free (`spawn ref read assets`).
- A requested sound or picture is a real file, not code synthesis.
- Order: own generator + `spawn upload <file>` (free), an existing store file, then `spawn make` (the person's Spoins: state price, wait for yes).
- Make the file before code names it and check it exists: the manual and `spawn make --help` disagree on whether saving creates it.
- No binaries in git (SVG is fine); database rows hold asset names only.

## Performance

- Measure with the F3 GPU panel and `spawn here --devices` (real devices, errors, start-up stages).
- Scale cosmetic counts, shader steps and cosmetic physics by `camera.detail`/`detail`; area counts by detail squared; cosmetics are 0 at 0.25 and below. Never scale base visuals, hit tests, controls or rules.
- Instance repeats, give `mesh` a `lod`, set `bounds` for animated poses. Many movers: `T = struct({...})`, `T.list(n)`, `+=` on vector row fields. Heavy pure work: `await f(inputs)` in an async step, or a Worker. Rebuild HUD on `changed`/`gone`.
- Phones are the limit: texture memory, `gpu.limits` (textures per stage, storage bindings **[seen]**), garbage pauses; `page.lowMemory` and `room.rejoin()` for long sessions. Check `gpu.features`, `import()` that path and keep a fallback.

## Test and ship

| Command | Runs | Note |
|---|---|---|
| `spawn preview --check` | compile | no browser |
| `spawn preview` | local, unpushed files | private state; needs a WebGPU browser |
| `spawn play < play.js` | last push, alone, fresh | real input, `check()`, pictures; exit 1 on failure |
| `spawn play --room dev` | last push, build room | others see you; 100 per 7 days |
| `spawn look --glass phone` | last push | picture and errors; 200 per 7 days; a drawn page, not a phone |

- `play` and `look` never test uncommitted edits. A solo run proves nothing about sharing, ownership or saves.
- In preview, `__core.edges.drew` marks first draw and `__core.edges.whole > 0` loaded art.
- Browsers need a real GPU; headless Chromium on Linux needs `--enable-unsafe-webgpu --use-angle=vulkan --enable-features=Vulkan --disable-vulkan-surface`.
- `git pull`, then push `main`: it reloads the build room live, maybe with people in it, and others may push too. The first commit line shows in the creator's chat.
- Read the push's `remote:` lines: faults are listed **but the push lands anyway**; "no compile result yet" is not a pass.
- `spawn publish --notes "what players will notice"` reaches players and needs the person's yes; then check `spawn here` for errors.
- A build room with rules switched off proves nothing about the live game.

## In the builder **[unconfirmed]**

- Where the world keeps Notes, read them first, pin a finding on the affected instance with a camera on it, check the pin, never invent coordinates. Only the creator marks one done.
- Regular players' requests give no edit authority.
- Undo and Redo cover room edits on this device, are finite and may refuse over another builder's change. Keep a source checkpoint.
- A missing add-on tool means a draft only; install or release nothing unasked.
- F3 performance info is view evidence; a portrait preview proves framing only.

## Traps

- A save reruns only changed statements: handlers, timers, sounds, spawned things, boxes and written fields survive. Reload fresh before believing a fix or bug.
- A JS module can arrive without exports, shown only by a caught browser error: 1.7 MB failed, 0.66 MB worked; keep data modules near 0.5 MB **[seen]**.
- `files.bytes` cannot read an unpushed file in `preview` **[seen]**. `.md .txt .bin` load only if a line quotes the file or folder.
- Preview with UI, no models and 409 errors: run `--check` and restart preview **[seen]**.
- One-shot events need a scope (player, visit or round) and a way to rearm for testing. Paid or slow requests are numbered: check for an existing job before resubmitting, and skip ids that saved receipts still use, since saves outlive room resets.
- Give each request its own approval object, not one shared mailbox. Never cache a partly synced snapshot; check a reply lists exactly what was asked.

## Not confirmed

How `preview` handles several tabs as players; module and upload size limits beyond those above.
