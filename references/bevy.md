# AnEntrypoint Bevy guide

**Bottom line: to make a game on [AnEntrypoint/bevy](https://github.com/AnEntrypoint/bevy), write a folder of places, templates and `ctx` scripts and run one command. You get a browser site with Bevy drawing, avian physics, sound, UI, touch and wireweave multiplayer, with no Rust and no account. Start by copying `scripts/spawn6/fixtures/small`.**

Checked by reading code, tests and CI. Numbers are the repository's own records, mostly desktop and laptop GPUs, not phones.

Porting an existing Spawn game is not covered here: the only porting guide is [AnEntrypoint/sport](https://anentrypoint.github.io/sport/).

## Start

Needs Node (CI uses 24), `tar`, network for the prebuilt engine and a WebGPU browser. Run from the checkout:

```
cp -r scripts/spawn6/fixtures/small ../mygame
node scripts/spawn/convert.mjs ../mygame ../mygame-site --offline
python3 -m http.server 8000 -d ../mygame-site
```

Open `http://localhost:8000`. The script is named for conversion but is the build command. CI builds this folder and two software-rendered browsers play it in one room (`spawn.yml`, `spawn-rooms.yml`): a yard, a walker, a crate, a lamp and a clock on screen.

| Path | Holds |
|---|---|
| `.spawn/engine.yaml` | `semver: 6.0.0`, which selects this format |
| `world.config.yaml` | player and camera templates, default place, inputs, UI script |
| `templates/*.js` | reusable things: primitive, material, physics, behaviour, tags |
| `places/<place>/config.yaml` | gravity, spawn point, sky, time of day, terrain |
| `places/<place>/cells/x0z0.scene` | the things placed, with per-thing overrides and children |
| `places/<place>/sim.js` | `tick(ctx)` at a `cadence`, for place rules |
| `scripts/` | behaviours: `onSpawn`, `onInput`, `update`, `onArrive`, `onLeave`; UI returns HTML |
| `mods/<name>/` | self-contained add-ons with inputs and attach rules |

```js
export function onInput(ctx, input) {
  ctx.self.velocity.x = (input.axes.moveX ?? 0) * 5;
  if (input.pressed.jump && ctx.self.grounded) ctx.self.velocity.y = 9;
}
```

```yaml
crate:
  template: templates/crate.js#crate
  feetPosition: {x: 2, y: 0, z: 0}
```

- **Read `CONVERSION.md` in the output every time.** Exit 0: built. Exit 2: something you used is missing and the site is incomplete. Exit 1: the command failed.
- Publish: make the output its own repository, set Pages' source to GitHub Actions, push `main`; the workflow is generated. `--id` keeps saves and rooms stable without a git remote.
- Check: `npm ci`, `node scripts/spawn-room-witness.cjs ../mygame-site ../shots --walks=keys`, then play it on two devices.
- `--engine <dir>` uses your own engine build (`scripts/build-spawn.sh`; Rust, `wasm-bindgen` 0.2.129).

## What you get

| Area | In the runtime (`web/spawn6/`) |
|---|---|
| World | places and travel, `ctx.world/place/self/session` state, `spawn`, `destroy`, queries, events, timers, `sleep`, tweens |
| Land | heightmap terrain, voxels, splines and roads, scatter and grass, tilemaps, water |
| Physics (avian) | static, dynamic, character bodies; joints, ragdolls, raycasts, overlaps, jump and traverse checks, `createWorld` for a private world |
| Look | primitives, `.glb` models with animation mixer, sprites, lights, sky and atmosphere, `three`/`tsl` node materials drawn by Bevy, particles and `fx`, post effects |
| Sound | `vibe` patterns, sounds and music through Web Audio |
| Play | cameras, actions and axes, pointer lock, touch controls, HTML HUD in a sandboxed frame, name tags, chat |
| Helpers | `builtin/` `math vec3 easing noise tween spline path nav ballistics terrain voxels lighting env` |
| Multiplayer | rooms and invites; the host runs shared behaviours and `sim.js`, your own player is predicted; join late |
| Data | `ctx.sql` (SQLite in the host's browser), saves per browser, player trade; `llm:*` jobs only with a model built into the browser |
| **Not there** | purchases, mail, image or video generation, moderation (passes all), lists of open rooms, the building editor |

Read the exports in `web/spawn6/builtin/` and `docs/SPAWN_CAPABILITIES.md` for names. There "tested" means a test mentions the name, and some rows (TSL, noise, water, lighting, joints, ragdoll) only under Node: try each in a browser before building on it.

### Use it well

- Put shared rules in the host's behaviours and `sim.js`; keep feel (camera, effects, HUD) local.
- `ctx.sleep()` anything idle, and set `sim.js` cadence as slow as the rule allows.
- Scatter repeats instead of placing each; use mods for optional systems.
- Ship your own `.glb`, pictures and sounds as files in the folder and name each by its exact path in a string; a `.glb` must hold its own data. `/cdn/` names come from Spawn's public store, and `--offline` without a cache gives flat stand-ins: never judge the look from those.
- Test on an integrated GPU: eight games ran at 34 to 60 pictures a second on one, first picture after 1.2 to 13.6 s (`docs/SPAWN_SPEED.md`).

### The second folder format

`world.yml`, one file per property (`schema`, `step`, `mesh`, WGSL `shader`) and things in YAML: typed synced memory and your own shaders, as in [Spawn 7](spawn7.md). Example `scripts/spawn/fixtures/small`; add `--library <folder>` to build it without a token. Its richer parts, physics among them, come from Spawn's library and need a Spawn token, so prefer the first format unless you need this control. There a thing is a number, the outermost loop over things decides whose device runs its lines, `+=` adds across players, and WGSL made from JavaScript must stay plain.

## Also in the stack, through Rust

No plug-in point exists for a new Rust game, and nothing here has carried a second, unrelated one.

| You want | Start from | State |
|---|---|---|
| Open living planet: sea and shore, weather, fire, digging, chopping, soft cloth and jelly, rooms | `crates/planet` + `crates/world`, wired as `wasm-viewer` | playable (`?play=1`) |
| Large unit battles: paths, combat, abilities, items, fog, bots, draft, lobby, replays | `crates/engine`, `src/shell`, `wasm-game` | playable (MOBA) |
| Deterministic fire, sand, water, breakage alone | `crates/world` | library |

- **Own crate:** like `wasm-game`, with its own `[workspace]`. Copy its `[patch.crates-io]` lines (Bevy render crates and `wgpu` are patched in `vendor/`), feature list, exact `wasm-bindgen`, `js-sys`, `web-sys` pins, `rust-version` and `.cargo/config.toml` wasm flags. Write your own `[profile.release]`: `wasm-game` defines only `iterate`.
- **Units game:** implement `Engine` (`crates/engine/src/seam.rs`): `tick`, `tick_number`, `hash`, `owner_of`, `view`, `units_of`, `bot_orders`; `Toy` in `src/net/room_tests.rs` is the smallest. The shell assumes heroes and 10 seats.

**Do not build on these:**

- Native `world <dir>` / `viewer <dir>` (`src/world.rs`, `src/script/`): no player input or audio; its `fx`, `vibe`, `tsl`, `postfx`, jobs and `sql` are stand-ins, its `createWorld` has no collisions and its `trade` rejects real trades.
- `src/platform` and `src/worldfolder.rs` (editor, store, asset rules): tested, used by no game.

The sections below are for Rust work and for judging the runtime.

## Data and ECS

- **Keep the sim out of many entities.** `EngineWorld` is one resource of parallel `Vec`s ticked in a fixed order (`tick.rs`); entities are the picture. Order of steps is behaviour.
- **Authority in integers:** Q16 positions (`fixed.rs`), byte grid, budgeted flow fields, cell buckets, batched radius search. Avian is float: `enhanced-determinism` makes its math portable, not fixed-point.
- **Fixed step:** `Time<Fixed>`, sim in `FixedUpdate`, network in `PreUpdate` and `PostUpdate`. Allow catch-up so a slow page still runs every tick (the game allows 5 s per frame).
- **Hash only what you send,** and hash words, not bytes, leaving out derived arrays: hashing path fields byte by byte took 43 ms of a 62 ms tick.
- **Do work when inputs change.** UI layout runs only on changed inputs (`ui_idle.rs`); unchanged status strings are not rewritten; a `run_if` that parsed the URL every frame cost 4.6 to 4.9 ms per second.
- **Static props are roots.** One moving child makes Bevy walk every child of that root each frame.
- **Amortise streaming:** cap spawns, drops and finishes per frame (vegetation: 128 drops, 16 spawns, 16 finishes, 1.5 ms).

## Main thread

In the browser every `AsyncComputeTaskPool` task runs on the main thread.

- Slice long work with `yield_slice` (`planet_lod/yield_slice.rs`), which runs after the frame paints; mark non-urgent work `background`. Bakes left unsliced were one 7.4 s task.
- Never `block_on` a future that yields: the page panics.
- Move heavy pure work to pump workers (`web/pump-worker.js`, `offload.rs`). Terrain and vegetation on workers: pump 4.9 to 7.8 ms per frame down to 1.1. Workers share no memory; pack jobs into one transferred buffer, detach results at once, and fall back to local work on failure.
- Upload big textures and buffers in pieces of about 1 MiB per frame; two 22 MB images in one frame cost 57 to 111 ms.
- Ship expensive startup tables as bytes, with a test that fails when they go stale (atmosphere, climate, sea).

## Shaders and pipelines

The largest hitches come from compiling during play.

- Use `PipelineBudgetPlugin` (`crates/planet/src/pipeline_budget.rs`) with a list of shader keys: record with `?recordshaders=1` in a scene that shows everything, check with `scripts/check-shader-keys.sh`. Compiles after ready fell from 19 to 0 and worst frames from 65-79 ms to 35-42 ms.
- Optional modules register keys with `pipeline_budget::warm_in_play`. Effects made on first use stalled 0.5 to 0.7 s.
- Each WESL compile is 15 to 120 ms; the vendored cache runs them between frames and reuses identical modules.
- Never mutate a material asset each frame: it rebuilds bind groups and re-specialises. Keep a static material and `write_buffer` the changing data.
- Join WGSL text carefully: a stray `@location` on a non-entry function passes naga and Chrome rejects the whole module.

## Draws and instancing

- One mesh, instances and storage buffers beat one entity per thing. Terrain is one indexed draw per view with 32-byte records; vegetation is GPU-culled and drawn indirect.
- Changing geometry: fixed slots inside one mesh, writing only changed slots into the vertex slab. Sea task 21 ms/s down to 7, mesh allocation 11 down to under 0.6.
- Avoid per-frame GPU objects. Reusing bind groups, views, samplers and small buffers (vendored `RenderDevice`) cut GPU-process WebGPU time from 112-118 to 93-96 ms/s on AMD. `mappedAtCreation` in a frame caused missed vsyncs on NVIDIA.
- Sort opaque instances nearest first: terrain main pass 1.7 ms down to 0.8 to 0.9.
- Draw extras inside the existing opaque pass on wasm rather than opening passes.
- Turn off what you do not use: `PbrPlugin { optional_effects: false }`, no gizmo, sprite or text plugins on pages without them, and `ClusterConfig::Single` with only directional lights.

## Culling, LOD and fill

- Cull per view, shadow views included (no near plane for casters). Skip whole chunks on the CPU before per-instance GPU tests; skip draw slots that cannot hold an instance.
- Tie LOD distance to triangle size on screen (trees: 3 px edge), hysteresis on switches, geomorph terrain over 0.5 s.
- A streamed quadtree must always draw exactly one level over any ground, keep finishing started builds and request a coarse cover for missing leaves; all three were real holes or overlaps, now checked by `scripts/check-terrain-holes.sh`.
- Know what bounds you before cutting: trees were vertex-bound on the AMD iGPU (only fewer triangles would help); grass was fill-bound (trimming clump quads took 2.75 to 2.13 ms).
- Render scale steps from 1 to 0.67 while frames exceed 22 ms (`web/wasm-boot.js`, on the play page); at 0.67 the picture differed 1.9% from native.

## Physics

- Add only the avian plugins you use (`planet_physics_plugins()`), and `default-features = false`.
- Skip the step while nothing can collide, integrating bit-identically (`physics_gate.rs`); one resting contact solved by avian cost 14 to 18 ms/s.
- Measure heavy colliders off the main thread (collider sampling: 302 ms/s to 0.3).
- `Collider::heightfield` matches its documented axes only for square grids. Joints need the `xpbd_joints` feature.
- Disabling `PhysicsTransformPlugin`, interpolation and sleeping together left no contact pairs. The recorded sphere benchmark (10,000 bodies in 3.6 ms) disables all three, so do not rely on it.

## Networking

- Model in use: host-authoritative lockstep. The host checks seat ownership and broadcasts accepted orders; clients tick only on those; hashes every 8 ticks trigger a rebuild from history. Recorded with ten clients: 473 to 492 bytes per client per second, host tick mean 4.6 ms, p99 at most 28 ms (budget 62.5).
- Browser side: `WireweaveTransport` (`web/shell/net.mjs`) behind the `Transport` trait; `Loopback` for offline. The planet room instead streams world state and compares hashes every 64 ticks, within 1400 B/s per peer.
- Test with the lossy profiles in `transport.rs` and `crates/world/src/lossy.rs`, then two separate browser processes. One shared GPU process froze a host while a joiner built shaders.
- Display-only data (effects, sounds, HUD, facing) stays outside the hash. Every peer must run the same build.

## Assets, loading, size and memory

- Keep assets out of the wasm: packs beside it (`scripts/pack-planet-assets.cjs`) took wasm from 61.5 to 44.8 MB, gzipped 23.7 to 13.4, and renderer memory from about 610 to 490 MB, since each worker held a copy.
- Ship brotli copies with a progress bar (`ship-planet-files.cjs`), since GitHub Pages serves only gzip. A script-made response loses the browser's compiled-wasm cache, so repeat visits compile again.
- `wasm-opt` (O3 by default in `build-wasm.sh`; the game build runs it only with `GAME_PROFILE=release`): main-thread busy time down 10 to 20%, shorter GC.
- Models: the game packer keeps position, normal, one UV, skin, clips and base colour only. GLB with meshopt and Basis needs decoding first. BC7 is desktop only; offer ASTC, ETC2 and RGBA8.
- Draw a stand-in until a model arrives, retry broken files, fetch in a priority order, and remember the match canvas may stay black for most of a minute on a slow CPU: show text in the page.
- Size is gated by `scripts/wasm-size-budget.json` (planet wasm 15 MB gzipped, game 20 MB). Raise a limit only with a reason.

## Build and CI

- Build and test on GitHub Actions: `compile/*` branches check every crate in minutes, `ci.yml` runs tests each in its own process on software Vulkan, `planet-wasm` and `game-release` publish builds.
- Iterate with `--profile iterate` or dev; release is fat LTO with one codegen unit and takes minutes and much memory.
- `scripts/build-wasm.sh` moves symbol names out of the shipped wasm into a names file. Keep it: release builds abort on panic and print only function numbers.

## Measure

- First ask if the browser's empty WebGPU page holds frame rate (`web/present-floor.html`, `?clearonly=1` for empty Bevy). One gate display ran the empty page at only 34 Hz on the integrated GPU.
- Count presented frames, not `requestAnimationFrame` callbacks (1798 against about 4800 in one flight).
- Interleave arms A-B-B-A on one machine; redo comparisons at load above about 5; do not build while timing; compare GPU pass times only at the same power state.
- Tools: `scripts/hitch-scan.sh` (attributes slow frames), `check-pose-passes.sh` (settled GPU passes, `?gputimer=1&labels=1`), `profile-window.cjs` (ms/s per function), `?inspector=1` (which itself costs time), `?systrace=1` in a feature build.
- Judge pictures at a frozen pose (`freeze=1`, `still=1`) by pixel difference.
- Software WebGPU proves loading, not speed or looks.

## Drawbacks and traps

| Drawback | Avoid it by |
|---|---|
| The folder runtime is bounded by what it offers and what a browser allows | check `CONVERSION.md` early; go to Rust only for a real gap |
| Peer to peer: a changed page can cheat | no prizes or money on the honour of a client |
| No Rust plug-in API; the shell is MOBA-shaped | own the game layer; reuse seams, not screens |
| Six vendored forks; a Bevy or wgpu upgrade means re-applying them | keep the patch lines in every manifest; do not use forked APIs in crates that build against registry copies |
| WebGPU only for the planet; no storage or compute on WebGL2 | design a plain look for any WebGL2 build and keep its hashes equal |
| Large download, long startup | packs, brotli, warm only what you use; slice plugin build (`wasm-viewer` `start()`) |
| Derived reflection registration lengthens every major GC | register only what you load by reflection; glTF scenes need it |
| GC pauses grow with executed wasm code and cannot be removed | `wasm-opt`, fewer plugins, fewer per-frame JS objects |
| New entity kinds, materials or fallbacks compile late | put them in the warm list; fail CI on unlisted keys |
| A device can be lost or lack features | reload once, then say so (`wasm-boot.js`); no timestamp query must still run |
| GPU memory and integrated GPUs are a real ceiling | budget buffers and textures; test the weakest target |
| A late joiner replays from tick 0; no snapshot | keep matches short or add snapshots; bulk replay took 64% of page time |
| No TURN server: some pairs cannot connect | forwarding through a third player works; say "cannot connect"; a relay password in a page is public |
| Hidden tabs throttle | run the tick from a worker timer (40 ms) and skip surface present |
| `target-cpu=native` in `.cargo/config.toml` | remove it for native binaries you ship |

## Gaps

The commands above were read from CI and code, not run for this page. There is no author manual for the `ctx` format in the repository beyond examples and exports. No second Rust game on the seam; no phone performance record; the planet inside the game was documented before it was first compiled; `README.md` still lists Lightyear netcode and `server`/`client` commands that the program lacks, so `scripts/verify.sh` cannot pass as written; several recorded numbers predate later changes.
