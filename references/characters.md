# Characters

Bodies, faces, hands, rigs and movement.

**Bottom line: decide what the player must read (effort, gaze, release), build form and rig for that, and judge it bare, in motion and as delivered.**

Numbers here are unmeasured starting points.

## Form

- Add no grips or speech rig the role does not need.
- Judge bare and unposed, full turn, before paint. Flat in every view means add volume; a highlight breaking at one angle means a kink or bad normals.
- Block masses separately and cross-section them; limbs are not tubes.
- Too short to reach: add a step, do not lengthen the limb. Do not bake a working pose's raised shoulder into the body.
- Keep body under openings until interrupted poses prove it stays hidden; restore it when clothing comes off.
- Clothing hangs from anchors with tension. Hair is rooted, tapered groups; check crown, edge-on and at rest after motion.
- Long coats get their own sweep for steps and crouching hips. Cuffs and hems have visible thickness.
- Creatures: the hock is the ankle, feathers overlap in fold order, membranes need spare folds. Plants: a branch hierarchy, varied orientation and age.
- Plants in wind: the stem carries the branches and tips bend most. Leaves never all hinge at the ground or sway in step.

## Face and hands

- Rings at elbows, a gusset at the shoulder, flow round seat and groin; poles on still areas. Try the other quad diagonal when a highlight snaps.
- Bend test an elbow or knee with one edge row on the joint and one each side. If inner rows stack into a hard ridge, route them round a small diamond of faces.
- Lids have thickness and sit on the globe; test a half blink. Eyes converge on near targets and lead the head.
- Mouth has an interior, upper teeth on the skull and lower on the jaw. M, B, P close; F, V put lip to teeth; check lead-in frames.
- Expressions combine with blink, breath and head turn; folds vanish at rest.
- Design a grip from the handle's section: cupped palm, opposing thumb. A thinner handle means more curl, not a smaller hand.

## Rig

- Order: rest pose, joint pivots, weights, then pair-specific correctives, rebuilt after topology changes. Debug in the order rest transforms, hierarchy, weights, correctives, export.
- At most 4 influences summing to 1, tested after quantisation. Spread forearm twist over twist bones.
- Check each joint alone with secondary motion off: a wrong arc is a bad pivot, a caved surface is bad weights.
- Transfer weights per layer, so a finger near a jacket does not drag it, and keep buckles and hard pieces rigid.
- One skin over the bones, never stacked shapes.
- IK takes a pole; out of reach it straightens and reports the shortfall, never stretches. Limit swing and twist separately.
- Skin normals with the inverse transpose.
- Retarget rest-relative rotations, scale translation by limb length, give root motion one owner.

## Motion

- A loaded pull runs grip, shoulder, trunk, floor: show preparation, slack, brace and recovery. On release the support vanishes, so feet settle; check there is floor room.
- Lock planted feet and grips, rotation included, in the frame of what they touch, such as a moving platform. Drive walk phase by distance. Heel lift pivots on the ball of the foot.
- Test extremes and halfway, reversed and interrupted: load, grip, release, twist, return. Interrupted motion recovers from where it is; a released contact ends and a re-grip starts fresh.
- Fire looping events over the interval (previous, now], crossing every period, so long frames skip no footstep.
- Events fire once across blends. Hair and cloth survive teleports and uneven frame time.
- Frame-safe spring: `v = (v + k*dt*(goal - x)) / (1 + c*dt + k*dt*dt)`, then `x += v*dt`.
- Vehicles: one dynamic body, a ray per wheel, impulses rather than written speeds.
- Check orientation of a grip, not only position.

## Delivered copy

Check every LOD and the in-game import: a small shoulder error is a large fingertip miss. Verify clip speed, events and grip in the build; a previewer may normalise time, and missing clip controls do not mean there is no animation.

---

An agent follows the same rules from [SKILL.md](../SKILL.md), section 7, and does not need to read this page too.
