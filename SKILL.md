---
name: gamebuilding
description: Build and improve games as an agent - scope a request, prove it by playing, and make it look, read and run well. Use when creating, changing or reviewing a game, its mechanics, models, characters, lighting, UI, assets or performance, including Spawn 7 games and games on AnEntrypoint's Bevy setup.
---

# Game building

**Bottom line: list what was asked, make each item fail a check, change the live game, play it, judge it in the player's own camera, and report only what you saw.**

## Always

1. **Keep the way back.** Keep originals and a working state. A new asset or export is a new version, never an overwrite.
2. **Play it.** Compiled is not played. A check you never saw fail proves nothing.
3. **Look at it.** Numbers catch broken files, not ugly ones. Only the person approves how it looks.
4. **Big before small.** Fix shape, light and feel before detail.
5. **Spend where the player can see.** Judge at play distance, on a phone and a desktop.
6. **Name your proof:** proposed, written, compiled, observed, played or approved. Unmeasured is "unmeasured". Silence, an unopposed suggestion or a closed task is not approval.

## Scope

- Write the crucial moment in present tense as the player: start, choice, feedback, consequence, way out of failure.
- Sort the brief into keep, change, free and unknown. A guess is not a requirement.
- One testable line per outcome. Split on "and", numbers and exceptions. "All" means enumerate the instances; a stub or one sample proves nothing broader.
- A screenshot of a defect shows the camera to use, not the target: "it shows blue" is not "keep it blue".
- Modes: an audit, review or identify request changes nothing, not even a trial swap, and with no baseline claims no gain; a verify pass repairs nothing; a repair changes the cause and what depends on it; a redesign may change the silhouette but respects named locks; "continue" means the open items, not replaying finished edits.
- Do all of what was asked and no more. List other ideas separately.

## Ask or proceed

- Find facts by reading and running the game.
- Ask when two answers lead to different work: one question, the trade-off in player terms, a recommendation that "yes" accepts.
- Reversible detail: choose, note it, continue.
- Irreversible (publish, player saves, a live session, removing what exists) or paid: stop and ask.

## The loop

1. **Define good:** what would disappoint a player?
2. **Capture a baseline** with fixed view, device and starting state. Reproduce the player's own failing view and keep it; never clear a fault by reframing.
3. **Make checks fail first**, with real input, seeded and resettable. A new feature's baseline is its absence. If a failing case passes, check revision, setup, camera and player state; never manufacture a failure. Keep one passing guard check beside it.
4. **Confirm you are editing the live path**, not an old copy or an unreachable menu.
5. **Test the riskiest assumption first.** When the approach is uncertain, try two different routes.
6. **Start the longest dependency chain**, fill waits with independent work, and get a playable version in early.
7. **Fix the cause:** the smallest change that explains every case, on the object that owns the fault. Fix shared sources once, prove one instance, then propagate and check each.
8. **Verify the finished batch** on the new revision, confirmed on screen. Exceptions: diagnosis and performance trials change one variable; visual work is checked after each stage.
9. **Play as a new player:** normal path, then failure, cancel, retry, reload, re-entry, touch. A teleport or staged camera isolates causes only.
10. **Replay the failed case, its neighbours and the whole journey**, reread the request, report.

## When it fails

- Label it: product, test setup, environment, or appraisal (works, but nobody notices). Each needs a different move.
- Keep the first evidence. Retry a suspected transient once. Choose between explanations with a test that would separate them.
- Two tries failing the same way means the theory is wrong: change the approach.
- New damage: go back to the working version. A broken assumption: return to the first decision that rested on it.
- A step never reached is "not reached", not passed. Never weaken a check.
- A result is void once revision, scenario, device, player count or start state changes.

## Half a mechanic is a bug

A rule touches trigger, timing, visible and audible cue, collision, permission, controls, failure path, saved state and tests. Change them together.

## Report

Outcome by outcome: pass, fail or blocked, with expected, seen and evidence. Anything unverified makes the whole result partial. Say what would unblock it.

## Read when needed

| Doing | Read |
|---|---|
| Large or long requests, history, references, several agents | [Scope and teamwork](references/scope.md) |
| Proving, comparing, diagnosing, handing over | [Review](references/review.md) |
| Mechanics, state cues, multiplayer, test design | [Gameplay](references/gameplay.md) |
| UI, controls, loading, previews, background work | [Interface](references/interface.md) |
| Lighting, materials, camera, image | [Look](references/look.md) |
| Modelling, mechanisms, UVs, baking, export | [Models](references/models.md) |
| Characters, creatures, rigs, animation | [Characters](references/characters.md) |
| Generating, shrinking or swapping assets | [Assets](references/assets.md) |
| Frame time and loading cost | [Performance](references/performance.md) |
| Building on Spawn 7 | [Spawn 7](references/spawn7.md) |
| Building on AnEntrypoint Bevy | [Bevy](references/bevy.md) |
