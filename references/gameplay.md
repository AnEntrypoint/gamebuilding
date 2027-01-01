# Gameplay

Cues, mechanisms and multiplayer: making sure the player always knows what they can do.

**Bottom line: one game state drives what the player sees, hears, may do and collides with; test the moments where it changes.**

## Cues

- Write each goal as "the player should ACT, understanding CUE, when CONDITION".
- Judge a cue by the choice it drives: does a new player know what it is, what to do and when, without a hint?
- Drive visual, sound, prompt, collision and permission from that one state. A timer matched to an animation is a second clock that drifts.
- A ready sound that plays when motion starts, not when the act is allowed, is moved. Do not speed up the animation.
- Never signal ready before the action is allowed; withdraw the cue as it ends. A false "go" is a gameplay bug.
- A visible latch or lock agrees with when the game allows movement. Report a mismatch; do not invent a rule.
- Require release before a held press can trigger a second action.
- Distinct sounds for arrival, ready, moving and stop. Stop loops when motion stops, play end hits once, fire "ready" at permission.
- Doubled sound: check local confirmation and the shared event are not both playing it.

## Readability

- Never let optional effects (glow, haze, mist) be the only sign of a state; players and detail settings reduce them.
- Carry state by shape, value, position and motion, not hue alone. Retest muted, colour-reduced, under the worst light and with reduced flashes.
- Hide one cue at a time in a copy and see whether the player's choice changes.
- Time first reliable recognition at real approach speed against the first possible input, also when occluded and on the way back.
- Check with normal UI and a thumb on the stick, portrait and landscape. No hover-only actions, no builder panel needed to play.
- "Looks open but I stop": find the blocker before changing art. Compare the narrowest opening along the whole route (guides, handles, diagonal approach) with the player's body. Test the widest traveller and longest reach, diagonally and over full height: a gap open at eye level can be blocked near the floor.
- A look-only request that exposes a misleading state: fix it if the request promises it, else report it separately. No unasked quests, resources or cinematics.

| Genre | Probe |
|---|---|
| Racing | is the turn read before braking must start? |
| Puzzle | does a fresh player say which object they would touch and why, also after reload? |
| Action | at commit, does the silhouette leave a fair reaction window? |
| Strategy | does a damaged unit read when surrounded and selected? |

## Mechanism states

List each mechanism's phases (absent, locked, moving, ready, obstructed, closing, joined mid-cycle) with what the player infers and what you verify. Transitions break, not resting states.

- Capture before, at and after each transition; reverse it, interrupt it, run a second cycle to catch drift.
- Anything that closes needs an obstructed state, tried from both sides and with two players.
- Inputs: tap and hold, simultaneous, repeated, failed, just before and after release, held through the change, backing out, sideways entry, leave and rejoin mid-action, saved against fresh, touch, the player with least information.

## Multiplayer

- Decide for each thing: shared or per viewer. A lift or gate is one for everyone; prompts, camera, local sounds and progress belong to each viewer.
- A late joiner gets the current pose and collision without old events replayed.
- Compare two clients in the same phase, including both requesting at once and one already inside. Local animation does not prove the other saw it.
- Keep lasting progress apart from temporary motion, so a rejoin or reset cannot corrupt saves.
- Treat whatever a player's device can write as forgeable, and judge wins and secrets where only the authority writes.

## Events and money

- A one-shot event needs a scope (player, visit or round) and a way to rearm it for testing.
- A paid or slow request is numbered: check for an existing job before sending it again. Give each request its own approval.
- Never cache a partly synced snapshot.

## Test design

- Test invariants and both sides of every boundary over several seeds.
- Generate variants from a table with listed exceptions, and check every instance.
- Cover two or more players, a late joiner, lose, retry, second round, reload, leave and return; tall, wide and square screens.
- Never prove a save migration by resetting: test fresh, returning and older saves on copies.

---

An agent follows the same rules from [SKILL.md](../SKILL.md), section 10, and does not need to read this page too.
