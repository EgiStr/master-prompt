# master-prompt

You know what you want, but not the words experts use for it. `/master-prompt` is a Claude Code skill that finds those words, teaches them to you, and rewrites your rough prompt the way an expert would.

![Two renders of a GT-R request. Left: a red car made from code shapes. Right: an orange Nissan GT-R R35 with realistic paint and shadow.](docs/images/gtr-before-after.jpg)

Both came from the same request: `built me nissan gtr r35 realistic 3d in three js`. On the left, Claude got that line as it is. On the right, it got the [master prompt](examples/gtr-r35-threejs.md), which said to start from a licensed 3D model instead of building the car in code. [How the photos were made](#how-the-photos-were-made)

## Install

As a Claude Code plugin:

```
/plugin marketplace add EgiStr/master-prompt
/plugin install master-prompt@master-prompt
```

Then type `/master-prompt:master-prompt <your rough prompt>`.

Or copy the single file [`skills/master-prompt/SKILL.md`](skills/master-prompt/SKILL.md) to `~/.claude/skills/master-prompt/SKILL.md`. Then the command is just `/master-prompt <your rough prompt>`.

## Use

```
/master-prompt built me nissan gtr r35 realistic 3d in three js
```

You get:

1. **What you want**, in one or two sentences, with the other ways your prompt could be read.
2. **Who builds it and with what**, because the right expert method depends on the tool.
3. **A dictionary** of 8 to 12 expert terms: your words, the expert word, its plain meaning, what it changes, and a source.
4. **The master prompt**, ready to paste into a new session: goal, specs, steps with checks, what "done" means, what to avoid.
5. **What may be wrong**, and what it could not verify.

Then it stops. It does not build anything until you say so.

Tips:

- Name the tool if you know it. Without "three js", the same car request became a Blender and Unreal plan.
- Write in your own language. The explanation follows it, and the expert terms stay in English.
- It runs only when you type it. It needs web access, and took 2 to 3 minutes per prompt in testing.

## Examples

| Rough prompt | Result |
|---|---|
| `built me nissan gtr r35 realistic 3d in three js` | [GT-R in three.js](examples/gtr-r35-threejs.md) |
| `just built me browser client game` | [Browser game](examples/browser-game.md) |
| `buatin video iklan kopi yang keren kayak di tv` | [Coffee ad, in Indonesian](examples/coffee-ad-indonesian.md) |

## How the photos were made

Each side is one run in a fresh Claude Code session with the same model (Claude Opus 5.5) and the same tools. One run each is a demonstration, not a benchmark.

**GT-R.** The two sides did not start with the same material. The master prompt asks for a licensed 3D model, so a person picked and downloaded one, and the run was also told that the model's parts had no names. The rough prompt never asked for a model, so that run had none. The result on the right still has known faults: the car is 1.6% too low, the rear tyres sit 3 to 8 mm above the floor, and the frame rate was not measured on a real graphics card.

**Browser game.** Here the pictures look almost the same:

![Two similar arcade dodging games on dark backgrounds.](docs/images/game-before-after.jpg)

The master prompt changed what is underneath: separate modules, automated tests and a production build, where the rough prompt gave one HTML file. The 6 tests pass and the build runs, but the session hit its 25-minute limit before its final report. The rough prompt took 90 seconds. For a small game, it may be all you need.

## Credits

- The approach builds on `reframe` and `sharpen` from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT).
- The car on the right is ["2017 Nissan GT-R (R35)"](https://sketchfab.com/3d-models/2017-nissan-gt-r-r35-46e3bffbaf404441b9fff6e4b416c88e) by supercarmodels, listed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Materials, lighting and compression were changed. The model file is not in this repository.
- The lighting is [Studio Small 09](https://polyhaven.com/a/studio_small_09) from Poly Haven (CC0).
- Nissan and GT-R are trademarks of Nissan. This project is not connected to Nissan.

## Contributing

Open an issue with your rough prompt, the output, and what an expert in that field would have done differently. To change the skill, edit `skills/master-prompt/SKILL.md`, test it in a fresh session on a prompt from another field, and include the output in the pull request.

## License

[MIT](LICENSE)
