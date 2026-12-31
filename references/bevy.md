# Bevy

**Bottom line: to run a Spawn 7 game on Bevy, or ship a new one written the Spawn way, use the converter in [AnEntrypoint/bevy](https://github.com/AnEntrypoint/bevy): your JavaScript, YAML and WGSL stay, while Bevy, avian and wireweave replace the engine. It is not a port to Rust. Fix conversion defects by rule in the converter, never per game or in the output.**

Read the repository's `docs/SPAWN_CONVERTER.md` and `AGENTS.md` first; where documents and code differ, the code wins.

## Convert

```
node scripts/spawn/convert.mjs <game dir> <out dir>
```

| Exit | Meaning |
|---|---|
| 0 | all carried over, except what needs Spawn's servers |
| 2 | something the game uses was not carried over: the site is incomplete |
| 1 | the command failed |

- Read `<out>/CONVERSION.md` every time, even on exit 0: gaps by file and line, server calls, missing assets, stand-ins.
- It needs Spawn's library, fetched with your Spawn token (`--token-file`) or read from cache (`--offline`). With neither, only the game's own files are read.
- The engine comes from `web/spawn/engine` if built (`scripts/build-spawn.sh`), else the repository's `spawn-engine` release, or `--engine <dir>`.
- Other flags: `--library <dir>`, `--world <id>`, `--id <word>`, `--refresh`, `--media=remote`, `--without-engine` (the page will not start).
- Spawn 6 games are detected and converted by the same command.

## A new game

- Supported: write an ordinary [Spawn 7](spawn7.md) folder, convert early and keep converting.
- Native Rust: no starter template or general game API. Treat it as a Bevy game from scratch. `src/games/`, `crates/engine` and `crates/planet` are specific games to learn from; seams are `Engine` (`crates/engine/src/seam.rs`), `Transport` (`src/net/transport.rs`) and `web/shell/net.mjs`. How to plug in a new game is undocumented.

## How Spawn maps

| Spawn 7 | Here | Watch for |
|---|---|---|
| Typed synced memory | a column table per property in Bevy's wasm world, indexed by row; typed array views in JS | a thing is a number, none is `null`; test with `rowOf`, not `typeof` |
| Who runs a line | added by the JS rewrite, decided by `net/authority.mjs` | the outermost loop over things decides; inner loops do not; after `break` it stands until the function ends |
| `+=` across players | rewritten so additions add | plain `=` is still a claim |
| `server = true` | the host's writes count | holds among honest players; a changed page can cheat |
| Tools, `step(dt)` | Bevy's fixed schedule | tick order: remote changes, input and frame, single things' steps, tools, library mains, physics, `on tick`, flush, sync |
| `frame` handlers | Bevy's frame | `.pressed`, `.released` read 0 in a frame without a tick |
| `Math.random`, `Date` | provided by the runtime | `random` matches across devices inside ticks only |
| WGSL, `${f.wgsl}` | linked by the converter; shared fields in one storage buffer | only a JS subset converts |
| `lib/physics`, `lib/ray` | avian, `crates/spawn/src/physics` | a page never moves a body another page runs |
| Input, UI boxes | the page's device layer, not Bevy's | gate personal input and HUD; paint an `OffscreenCanvas`, not the game canvas |
| Sound | browser `AudioContext` | resumes on a press |
| `cdn/` assets | fetched, cached, written into the site | offline output holds flat stand-ins |
| Rooms | wireweave, peer to peer, no game server | no TURN server: players behind different home routers may not connect |
| Player saves | that player's browser | nothing follows to another device |

## Does not convert, or differs

| Feature | On the converted site |
|---|---|
| Purchases (`sell`) | unavailable |
| Voice, in-engine agent jobs, `playerState` | fail as if the service were away |
| Model prompt jobs | only with a model built into the browser |
| `sql` jobs | SQLite in the host's browser; a new host has its own tables |
| `request` jobs | https addresses allowing other sites only; player tokens refused |
| Milestones, stats, scores | per browser; no boards between players |
| `check` (moderation) | passes every word unread |
| Headsets, parties, builder tools, hosted clips, travel to other games | not covered |
| Growing shared lists of positions, asset names made at run time | listed as gaps; check the report |
| Kept rooms | dropped when the build changes |
| Browser | WebGPU required, no WebGL fallback |

`page.moment` records only from the call on, without the `before` seconds.

A JS function turned into WGSL may not be async or a generator, nest a function, use rest, spread, `??` or labels, call something unknown before the game runs, or write what it does not own. The converter refuses by file and line.

## Fixing a defect

1. Reduce it to a failing `*.test.mjs` beside the part that owns it.
2. Fix the rule for every game; nothing in the converter names one.
   - Language behaviour (who runs a line, `+=`, random): `scripts/spawn/rewrite.mjs` only.
   - A core name a game reads: provide it and list it in `web/spawn/core/contract.mjs`.
   - Replace a library file (`web/spawn/lib/replaced.json`) only where Bevy or avian does the job, keeping every export the library imports.
3. Convert again; patched output is overwritten.
4. The core is written from Spawn's public reference and observed behaviour. Do not copy Spawn's engine code.

## Test

```
node --test 'web/spawn/**/*.test.mjs' 'scripts/spawn/**/*.test.mjs'
cargo test -p jayzee-spawn
node scripts/spawn-room-witness.cjs <site dir or address> <pictures dir>
```

- Keep the globs quoted; naming a folder finds no tests.
- The witness plays two pages in one room. Then play it yourself: join, reload, lose, retry, touch.
- Compare with the Spawn original at the same view (`scripts/spawn-compare.cjs`), after a click and a wait, with real assets.
- Use a real GPU. Software needs `?software=1` and proves little; the `spawn-live` CI workflow proves files arrive, not that the picture is right.
- Two pages on one computer cannot show that two homes connect.
- "There and tested" in `docs/SPAWN_CAPABILITIES.md` means names appear in a test, sometimes Node only, not that behaviour matches.

## Ship

1. Convert with a token or full cache into a folder that is its own repository.
2. Turn on GitHub Pages once, source GitHub Actions.
3. Push `main`: the generated `.github/workflows/pages.yml` deploys, and with `--media=remote` fetches and shrinks large pictures.
4. Play the live address on two devices.

## Traps

- A newer Spawn library can add what the converter lacks. Without `--library` it falls back to a cached build with no gap and says so in `CONVERSION.md`; with no such build it exits 2.
- Saves and rooms are keyed by game id, from the folder's git remote, else its name. A copy without `.git` needs `--id`.
- Files under `media/<hash>` are cached forever: new bytes need a new name.
- A picture that carries numbers is wrong as a stand-in (a depth map turns solid).
- Large games need much graphics memory (one page of the heaviest measured used about 1.4 GB), and measured frame rates on an integrated GPU ranged from display rate to about half (`docs/SPAWN_SPEED.md`). Test on the slowest target.
- Native code only: Bevy crates are patched per manifest (`vendor/`), so a new crate without the same `[patch]` lines builds a different engine.
