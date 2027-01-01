# Interface

Controls, menus, loading and previews that never take over from the player.

**Bottom line: never take the player's focus, camera or decision away because something finished late.**

Numbers here are unmeasured starting points.

## Controls

- Buttons at least 48 px, inside the safe area, clear of thumbs and the middle of the view. Show touch controls only for touch.
- On a phone the move stick goes lower left and the buttons lower right, the main act largest. The player has the middle third, words the top. An invisible box over a button eats presses.
- Fit the longest label on tall, wide and square screens.
- Teach the first action by its control and say why a step is blocked. A tutorial teaches one move at a time, advances only on a real change, then repeats it on a different case.
- While a text field or menu has focus, ignore game keys and zero held movement.
- Escape closes one layer. Leaving a temporary camera mode restores the previous view.
- A drag counts after about 8 px. Offer "next" to cycle overlapping picks.
- Pinch zoom anchors at the finger midpoint. Smooth with `1 - exp(-k*dt)`, cap `dt`, scale pan and dolly to object size.
- Honour reduced motion, reduced flashing, invert-Y, sensitivity and field of view. Stop auto-spin once the player takes control.
- Save movable control positions as fractions; a late settings load must not undo a drag.

## Lists and panels

- Keep focus, caret, scroll and drafts across rebuilds; do not rebuild a list while someone types, and rebuild on change, not every step.
- When a filter hides items or selections, show how many, with a one-tap clear.
- A live log stops following when scrolled up, counts new lines and trims visibly.

## Loading and previews

- Ticket each async load and drop replies for what is no longer selected.
- Every load has a time limit, a plain error and a Retry that keeps the camera.
- Check something was actually drawn, else show a fallback; valid bytes can render blank.
- Late data never moves a camera the player has turned.
- Frame a preview from measured bounds, choosing the angle by shape (flat, long, upright).
- Cap preview caches; release object URLs, cameras and spawned models on close.
- Enable Apply only after both sides loaded and each distinct change was shown.

## Background work

- Hold finished results while the player is reviewing; do not change the scene under a decision.
- Cancelling a wait does not cancel the job: keep watching, label late arrivals, do not auto-apply.
- After rejoin restore pending work with auto-apply off; never rebind targets by name.
- Before placing or teleporting, check ground, headroom and players, offer a way back, and fail whole.

---

An agent follows the same rules from [SKILL.md](../SKILL.md), section 11, and does not need to read this page too.
