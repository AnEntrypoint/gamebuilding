---
name: gamebuilding
description: Build and improve games as an agent - scope a request, prove it by playing, and make it look and run well. Use when creating or changing a game, its models, lighting, assets or performance.
---

# Game building

**Bottom line: list what was asked, make each item fail a check, change the game, play it, judge it in the player's own camera, and report only what you saw.**

## Always

1. **Keep the way back.** Keep originals and a working state. Every new asset or export is a new version, never an overwrite.
2. **Play it.** Compiled is not played. A check you never saw fail proves nothing.
3. **Look at it.** Numbers catch broken files, not ugly ones. Only the person approves how it looks.
4. **Form before surface, big before small.** Fix shape, light and feel before detail.
5. **Spend where the player can see.** Judge and budget at play distance, on a phone and a desktop.
6. **Say what kind of proof you have:** proposed, written, compiled, observed, played, or approved. Unmeasured is "unmeasured".

## Ask or proceed

- Find facts by reading and running the game. Ask only for decisions that are irreversible or unknowable.
- One question at a time, with a recommendation that "yes" accepts.
- Reversible detail: choose, write it down, continue.
- Irreversible (publish, player saves, a live session, removing what exists): stop and ask.
- Do what was asked, all of it, and no more. Keep your other ideas in a separate list.

## The loop

1. **List the outcomes**, one testable line each. Split on "and", numbers and exceptions. "All" means enumerate the instances.
2. **Define good** before building: what would disappoint a player?
3. **Capture a baseline**: fixed camera, light, device, starting state.
4. **Write the failing checks** and run them red. Drive playable behaviour with real input, seeded and resettable.
5. **Make the whole batch of changes.** Get a playable version into the game early.
6. **Verify once** on the finished revision. Collect every failure, fix together, verify again. Visual work is the exception: check the same views after each stage.
7. **Play as a new player**: the normal path, then failure, cancel, retry, save and reload, re-entry, touch.
8. **Replay the whole journey**, reread the request, report.

If two tries fail the same way, the theory is wrong: change the approach, not the wording.
A result is void once the revision, scenario, device, player count or start state changes.
Never weaken a check to pass it.

## Half a mechanic is a bug

A new rule touches its trigger, timing, visible and audible cue, controls, failure path, saved state and tests. Change all of them together.

## Report

Outcome by outcome: pass, fail or blocked, with what you expected, what you saw, and the evidence. Anything unverified makes the whole result partial. Name what would unblock it.

## Read when needed

| Doing | Read |
|---|---|
| Lighting, materials, camera, image | [Look](references/look.md) |
| Modelling, topology, UVs, baking, rigs | [Models](references/models.md) |
| Generating, importing, shrinking or swapping assets | [Assets](references/assets.md) |
| Frame time and several players or agents | [Performance and teamwork](references/performance.md) |
| Building on Spawn 7 | [Spawn 7](references/spawn7.md) |

Thresholds in these files are starting defaults from working projects, not measured laws. Change one when your game shows it is wrong.
