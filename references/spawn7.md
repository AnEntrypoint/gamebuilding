# Spawn 7

**Bottom line: typed synced memory plus JavaScript plus WGSL on a WebGPU canvas. Read the engine's own manual (`spawn ref`, `spawn ref read <topic>`) before using an API; do not guess.**

Start with `spawn ref read properties who-runs-a-line globals input`, then `modeling`, `boxes`, `drawing`. No DOM, WebGL or 2D context on the game canvas.

## Files

- `world.yml` lists tools in run order; a tool exports `step(dt)`.
- A `.yml` file names things as blocks of properties; `per: player` makes one saved thing per player.
- A `.js` file is a property: `schema`, `starts`, `local`, `step` or `mesh`.
- Keep rules and effects in separate modules.

## Who runs a line

The rule that matters most in multiplayer.

- A line that reads nothing device-specific is a world rule, run once by the writer of the thing in its loop.
- A line reading me, input, pointer, canvas or camera is this player's act.
- `=` takes ownership of a thing until it rests, so give each player their own. `+=` and `-=` add across players.
- For every feature, decide shared or personal, and write it down.

## Input, UI, drawing

- Inputs are fields of type stick, button or aim. Gate input and HUD on `t.player === me`; remote inputs read 0.
- Nothing sounds before a press. Buttons about 46 px; keep hints below the top HUD and clear of thumbs.
- Prefer built-in mesh and box parts over custom shaders.
- Scale cosmetic counts by the detail setting, to 0 at 0.25 and below. Never cut base visuals, hit tests or rules.

## Traps

- `Math.random()` gives the same numbers on every device.
- World time stops in empty rooms.
- Another player's text reads empty until moderation passes: read it again each step.
- Saving reruns changed code in place, so old state can mislead. A room reset does not reset player saves.
- Renaming or repurposing saved fields breaks saves; add instead.
- Writing a position passes through solids; moving stops at them.
- Move an object's collision, sound and prompt with it.
- WGSL names are shared across shader strings.
- A build room with rules switched off proves nothing about the live game. Test the live path alone and with a full party, plus lose, retry and a second round.
- Documents drift: the code and the newest decision win.

## Working

- `spawn connect` once a session; `spawn doing "<task>"` when you switch.
- `spawn preview --check` compiles; `spawn preview` plays locally; `spawn play` drives controls; `spawn look` shows only what is pushed.
- Pushing to main reaches build rooms; publishing reaches players.
- Game assets: your own generator plus `spawn upload`, then a free store item, then paid generation after the person agrees to the price. No binaries in git.
