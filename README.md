# AGK Knowledge Base

**Practical implementation references, explanations and reproducible experiments for AppGameKit Studio / Tier 1.**

An independent, public knowledge base for developers and automated development agents working across AGK projects. It is not official AGK documentation or a catalogue of confirmed engine bugs. SonecBot and Crystal Columns are initial evidence sources, not dependencies.

## Start here

For any AGK code generation, implementation change or code review:

1. Read [AGK-CORE.md](AGK-CORE.md) in full **before writing or reviewing code**. It contains preventive language, compiler and implementation precautions.
2. Select the affected technical references below and read them before implementation. Read additional references when the change crosses subsystem boundaries.
3. Use articles for explanations and experiments or pinned sources for detailed evidence when needed. Do not load the entire knowledge base or the historical backlog for every task.
4. Check applicability to the actual project, AGK version, platform and architecture. Prefer newer applicable evidence when it supersedes older guidance; a newer hypothesis does not invalidate older verified evidence.
5. Apply the relevant precautions during implementation and static review. If a necessary reference is inaccessible, disclose the gap; do not claim it was consulted.

These are reading recommendations for external development agents, not permission to change any repository. Knowledge Base contributors must follow [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## Technical references

| Reference | Read when working on |
| --- | --- |
| [Arrays and data types](references/arrays-and-data-types.md) | Insert/Remove, dense storage, external indices, UDTs, hot-path data layout |
| [Sprites and resources](references/sprites-and-resources.md) | LoadImage, CreateSprite, sprite pools, ownership, loading and cleanup |
| [Rendering](references/rendering.md) | DrawSprite, visibility, Render/Sync/Swap, draw order, pixel placement, VSync |
| [Performance](references/performance.md) | Hot loops, lookup costs, caching, reciprocal arithmetic, profiling and fair comparisons |
| [Math and timing](references/math-and-timing.md) | Float arithmetic, timers, movement, update cadence, random events |
| [Collision](references/collision.md) | Scaled geometry, animated hitboxes, circle/box tests, multipart object ownership |
| [Input](references/input.md) | Keyboard/controller navigation, rebinding, modal capture, defaults and recovery |
| [HTML5](references/html5.md) | Browser export, persistence, exit, gamepad activation, caching and shortcuts |
| [Audio](references/audio.md) | Overlapping effects, loop production and sound-event ownership (open observations/proposals) |

The core and technical references provide the current actionable guidance and explicit limits. Reference IDs are stable; follow the linked source for precise evidence. The [source project index](references/source-projects.md) lists pinned revisions, with recent evidence first.

## Published explanatory articles

- [Timing and frame rates](topics/timing-and-frame-rates.md)
- [Rendering and pixel scaling](topics/rendering-and-pixel-scaling.md)
- [Collision and sprite scaling](topics/collision-and-sprite-scaling.md)
- [Testing methodology](topics/testing-methodology.md)
- [Keyboard input and safe rebinding](topics/keyboard-input-and-rebinding.md)
- [Persistent settings: Windows vs. HTML5](topics/html5-persistence-and-settings.md)
- [Browser exit versus desktop quit](topics/browser-exit-vs-desktop-quit.md)

## Experiments and historical evidence

- [10 ms timer gate vs. every-update movement](experiments/frame-update-comparison.md)
- [Growing flame circle vs. static axis-aligned box](experiments/circle-vs-box-collision.md)

Historical results apply to the cited revisions and conditions, not necessarily the latest game implementation. The full particle A–Q measurements are linked from the performance and resource references.

## Evidence and applicability

- **Locally tested:** developer-reported compile or runtime test; distinguish visual observations from measurements.
- **Code-reviewed:** supported by inspected source at a known revision, not necessarily an executed test.
- **Hypothesis:** plausible but unverified explanation.
- **Design decision / proposal:** intended behavior, not a confirmed implementation or engine rule.

An observation with missing evidence is not an established technical claim. Explicitly identify unrecorded conditions. Work status (e.g. Published) is independent of evidence strength. Separate custom game wrappers, collision, timers and rendering from AGK built-ins; Windows results do not prove HTML5 behavior.

## Open work and contributions

See [TODO.md](TODO.md) for the open work and candidate inventory. During the current restructuring it still retains the complete original evidence backlog; consult it when maintaining the Knowledge Base, not as routine implementation reading.

Report findings with the source revision, AGK version/platform, observed behavior, evidence, safe alternative and remaining limits. A short reference entry can be a complete contribution; a full article is optional. See [CONTRIBUTING.md](CONTRIBUTING.md) for the submission process and [AGENTS.md](AGENTS.md) for repository permissions.

## License and sources

This Knowledge Base uses the [Unlicense](LICENSE). Verify each source project's license at its cited revision before copying material. Initial sources: [SonecBot](https://github.com/ChristianEngel19820128/SonecBot) and [Crystal Columns](https://github.com/ChristianEngel19820128/Crystals). Further sources require separate review.
