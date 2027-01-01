# gamebuilding

One skill that teaches an AI agent to build better games on any engine: scope the request, prove it by playing, and make it look, read and run well.

Start at **[SKILL.md](SKILL.md)**. Engine guides, read only when that engine is in use: **[Spawn](references/spawn.md)** and **[AnEntrypoint Bevy](references/bevy.md)**.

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
