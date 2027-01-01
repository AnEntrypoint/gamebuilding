# gamebuilding

One skill that teaches an AI agent to build better games on any engine: scope the request, prove it by playing, and make it look, read and run well.

**To learn it yourself,** watch the [six short videos](videos.md) or read the pages below. **To give it to an agent,** [install the plugin](#install-in-claude-code) or point the agent at [SKILL.md](SKILL.md).

## Watch

[![Six short videos: from a request to a played game, clear cues, building from the job, making it look right, finding what is slow, and handing it to an agent](videos/01-from-request-to-played.jpg)](https://anentrypoint.github.io/gamebuilding/videos.html)

Six narrated videos of about a minute and a half: [from a request to a played game](videos.md#1-from-a-request-to-a-played-game), [one state, clear cues](videos.md#2-one-state-clear-cues), [build it from the job](videos.md#3-build-it-from-the-job), [make it look right, in order](videos.md#4-make-it-look-right-in-order), [find what makes it slow](videos.md#5-find-what-makes-it-slow), [hand it to an agent](videos.md#6-hand-it-to-an-agent).

## Learn

Written for people. Each page stands alone, so start with the one you need.

| Page | What you learn |
|---|---|
| [Scope and teamwork](references/scope.md) | turn a request into a testable list, recover history, share work between agents |
| [Gameplay](references/gameplay.md) | cues, readability, mechanisms, multiplayer, test design |
| [Interface](references/interface.md) | controls, menus, touch, loading, previews |
| [Look](references/look.md) | light, shadow, materials, image, and 24 checks |
| [Models](references/models.md) | geometry, mechanisms, collision, UVs, baking |
| [Characters](references/characters.md) | form, face, hands, rigs, motion |
| [Assets](references/assets.md) | make, shrink, redesign and swap models |
| [Performance](references/performance.md) | find and fix frame cost |
| [Review](references/review.md) | proof, comparison, diagnosis, hand-off |

Engine guides: [Spawn](references/spawn.md) and [AnEntrypoint Bevy](references/bevy.md).

## Install in Claude Code

```
/plugin marketplace add AnEntrypoint/gamebuilding
/plugin install gamebuilding@gamebuilding
```

The same from a shell:

```
claude plugin marketplace add AnEntrypoint/gamebuilding
claude plugin install gamebuilding@gamebuilding
```

## Commands

| Command | Focus |
|---|---|
| `/gamebuilding:gamebuilding` | the whole request |
| `/gamebuilding:superagent` | lead several agents |
| `/gamebuilding:builder` | models, mechanisms, characters |
| `/gamebuilding:beautify` | light, materials, image; add `audit` or `verify` |
| `/gamebuilding:hotmesh` | route model work |
| `/gamebuilding:generator` | textured models from images to a byte budget |
| `/gamebuilding:create` | a new model from a description |
| `/gamebuilding:optimize` | cheaper linked versions of models |
| `/gamebuilding:remix` | total redesign of a model |
| `/gamebuilding:remix-procedural` | redesign a procedural design |

## Other agents

Clone the repository and point the agent at `SKILL.md`:

```
git clone https://github.com/AnEntrypoint/gamebuilding
```
