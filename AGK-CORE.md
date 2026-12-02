# AGK Core — preventive implementation reference

**Scope:** AppGameKit Studio / Tier 1. Read this entire file before generating, changing or reviewing AGK code. Then read the relevant current technical reference before implementation; use articles and experiments for explanations and historical evidence. This is a conservative implementation reference, not an official language specification or an exhaustive API list.

**Evidence:** Locally tested = developer-reported execution or compile; Code-reviewed = pinned source inspected; Hypothesis / Evidence missing = not established. Prefer newer applicable evidence when it supersedes older guidance; recency alone does not establish a stronger claim. A safe convention is not proof of an engine restriction. AGK version/platform were not recorded for the compiler reports below. Do not repeat accepted tests without a concrete reason (changed version, regression, incompatible context or a claim that needs stronger evidence).

## Language and compiler pitfalls

### LANG-003 — Assign function results before returning
**Locally tested / Code-reviewed.** `endfunction GetSpriteVisible(SpriteID)` produced `Cannot use a function call here`. A working alternative (excerpt; declare the local inside the function):

~~~agk
local Result as integer
Result = GetSpriteVisible(SpriteID)
endfunction Result
~~~

As a precaution use the same pattern for `exitfunction` when returning a function result. Only the displayed endfunction case is confirmed; other expressions and exitfunction remain unisolated.
[Failing source](https://github.com/ChristianEngel19820128/SonecBot/blob/3bdbf8b8ffda93060b9b9388bcfa2409805a2c8c/source/sonec/jetfire_debug.agc#L428-L431) · [Corrected source](https://github.com/ChristianEngel19820128/SonecBot/blob/71ca85b3025f7bdb7bdeb02221ca1816f224172f/source/sonec/jetfire_debug.agc#L428-L433)

### LANG-002 — Avoid reserved or ambiguous identifiers
**Locally tested / Code-reviewed:** `Lower` and `Upper` were rejected as reserved words. Use `LowerBound` / `UpperBound`.
**Developer recollection / Evidence missing:** `Left`, `Right`, `Mid` also caused reported identifier conflicts; exact diagnostics and revisions are missing. Prefer `LeftEdge`, `RightEdge`, `MidIndex`. Do not claim these three are confirmed reserved words.
[Failing declarations](https://github.com/ChristianEngel19820128/SonecBot/blob/e6f62eb47423474780dc782adcc75e6485608e5b/source/sonec/explosion_debug.agc#L342-L343) · [Corrected revision](https://github.com/ChristianEngel19820128/SonecBot/commit/e849b1d2909be90e301eadcef1a2d811d2941298) · [Open evidence](TODO.md)

### LANG-004 — Use proven parameter patterns
**Locally tested / Code-reviewed:** grouping output fields in a user-defined type (UDT) passed by reference worked, e.g. `function RasterClipAxis2(Window ref as TRasterAxisWindow2, ...)` (abbreviated signature). Do not assume individual integer, float or string parameters support `ref`; the reported scalar restriction is not yet isolated. Prefer a normal return value for a single output or a UDT when grouped mutable outputs are appropriate.
[Working UDT example](https://github.com/ChristianEngel19820128/SonecBot/blob/e849b1d2909be90e301eadcef1a2d811d2941298/source/sonec/math.agc#L167-L175) · [Open evidence](TODO.md)

### LANG-001 — Do not assume Max() is available
**Locally tested / Code-reviewed.** The reported compiler rejected `Max(80, Paint.Red)` with `"Max" is not a recognised function or command`. Use a comparison, e.g. `if CrossRed < 80 then CrossRed = 80`, after assigning the input. Verify unfamiliar commands against the applicable AGK API; a custom helper may exist in a particular project.
[Failing source](https://github.com/ChristianEngel19820128/SonecBot/blob/98809d0cb764c942ab8cd0fe50af4b35c519d647/source/sonec/intro_paintball.agc#L168) · [Corrected revision](https://github.com/ChristianEngel19820128/SonecBot/commit/d3b121daee5dde2e583e3597c0745f6b1ddc3136)

### LANG-005 — Make fractional arithmetic explicit
**Code-reviewed / developer-tested project change:** Prefer `1000.0 / Span` rather than `1000 / Span` when a fractional quotient is required; choose a suitable result type and guard against zero where relevant. Do not assume the float assignment target or a later `* 1.0` necessarily determines intermediate arithmetic. Nested expressions and integer/float combinations remain unisolated.
[Timing and frame rates](topics/timing-and-frame-rates.md#3-keep-calculations-floating-point-when-fractions-matter) · [Open evidence](TODO.md)

## Frequent implementation pitfalls

- **Manual drawing (Locally tested / Code-reviewed):** Hidden sprites disappeared in the tested Jetfire manual `DrawSprite` path. Keep sprites visible at draw time; manage visibility afterward if automatic Render/Sync follows. See [REND-001](references/rendering.md#rend-001--manual-drawsprite-and-visibility) for evidence and Swap-only limitations.
- **Timing (Code-reviewed / local visual tests):** A timer gate can skip updates at high FPS; use actual elapsed time for time-based motion and check whether per-update random attempts depend on frame rate. [Timing reference](references/math-and-timing.md).
- **Custom collision (Code-reviewed / selected local tests):** Never apply a scale twice to already scaled dimensions; update custom hit geometry when visual scale changes if contact should follow it. [Collision reference](references/collision.md).
- **Input (Locally tested / Code-reviewed):** Keep recovery menu controls independent of remappable gameplay keys; wait for release of the opening input before capture. [Input reference](references/input.md).
- **Platform boundaries (Locally tested / Code-reviewed):** Do not assume desktop quit, storage or input behavior transfers to HTML5. [HTML5 reference](references/html5.md).

## Select further reading

- Arrays, UDTs, deletion and indices: [data types](references/arrays-and-data-types.md).
- Sprite loading, pooling and ownership: [resources](references/sprites-and-resources.md).
- Hot loops, measurements and optimization: [performance](references/performance.md).
- Drawing, visibility and pixel placement: [rendering](references/rendering.md).
- Arithmetic, motion and event rates: [math and timing](references/math-and-timing.md).
- [Collision](references/collision.md), [input](references/input.md), [HTML5](references/html5.md), [audio](references/audio.md).

Read only affected references. Use [testing methodology](topics/testing-methodology.md) for evidence and comparisons. During migration, [TODO.md](TODO.md) retains the original inventory; do not load routinely. New findings require evidence and scoped approval; see [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md).
