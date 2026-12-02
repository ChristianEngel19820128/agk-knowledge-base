# AGK Core — preventive implementation reference

**Scope:** AppGameKit Studio / Tier 1. Read this entire file before generating, changing or reviewing AGK code. Then consult the relevant topic or experiment for the task. This is a conservative implementation reference, not an official language specification or an exhaustive API list.

**Evidence:** Locally tested = developer-reported execution or compile; Code-reviewed = pinned source inspected; Hypothesis / Evidence missing = not established. A safe convention is not proof of an engine restriction. AGK version/platform were not recorded for the compiler reports below. Do not repeat accepted tests without a concrete reason (changed version, regression, incompatible context or a claim that needs stronger evidence).

## Language and compiler pitfalls

### LANG-001 — Do not assume Max() is available
**Locally tested / Code-reviewed.** The reported compiler rejected `Max(80, Paint.Red)` with `"Max" is not a recognised function or command`. Use a comparison, e.g. `if CrossRed < 80 then CrossRed = 80`, after assigning the input. Verify unfamiliar commands against the applicable AGK API; a custom helper may exist in a particular project.
[Failing source](https://github.com/ChristianEngel19820128/SonecBot/blob/98809d0cb764c942ab8cd0fe50af4b35c519d647/source/sonec/intro_paintball.agc#L168) · [Corrected revision](https://github.com/ChristianEngel19820128/SonecBot/commit/d3b121daee5dde2e583e3597c0745f6b1ddc3136)

### LANG-002 — Avoid reserved or ambiguous identifiers
**Locally tested / Code-reviewed:** `Lower` and `Upper` were rejected as reserved words. Use `LowerBound` / `UpperBound`.
**Developer recollection / Evidence missing:** `Left`, `Right`, `Mid` also caused reported identifier conflicts; exact diagnostics and revisions are missing. Prefer `LeftEdge`, `RightEdge`, `MidIndex`. Do not claim these three are confirmed reserved words.
[Failing declarations](https://github.com/ChristianEngel19820128/SonecBot/blob/e6f62eb47423474780dc782adcc75e6485608e5b/source/sonec/explosion_debug.agc#L342-L343) · [Corrected revision](https://github.com/ChristianEngel19820128/SonecBot/commit/e849b1d2909be90e301eadcef1a2d811d2941298) · [Open evidence](TODO.md)

### LANG-003 — Assign function results before returning
**Locally tested / Code-reviewed.** `endfunction GetSpriteVisible(SpriteID)` produced `Cannot use a function call here`. A working alternative (excerpt; declare the local inside the function):

~~~agk
local Result as integer
Result = GetSpriteVisible(SpriteID)
endfunction Result
~~~

As a precaution use the same pattern for `exitfunction` when returning a function result. Only the displayed endfunction case is confirmed; other expressions and exitfunction remain unisolated.
[Failing source](https://github.com/ChristianEngel19820128/SonecBot/blob/3bdbf8b8ffda93060b9b9388bcfa2409805a2c8c/source/sonec/jetfire_debug.agc#L428-L431) · [Corrected source](https://github.com/ChristianEngel19820128/SonecBot/blob/71ca85b3025f7bdb7bdeb02221ca1816f224172f/source/sonec/jetfire_debug.agc#L428-L433)

### LANG-004 — Use proven parameter patterns
**Locally tested / Code-reviewed:** grouping output fields in a user-defined type (UDT) passed by reference worked, e.g. `function RasterClipAxis2(Window ref as TRasterAxisWindow2, ...)` (abbreviated signature). Do not assume individual integer, float or string parameters support `ref`; the reported scalar restriction is not yet isolated. Prefer a normal return value for a single output or a UDT when grouped mutable outputs are appropriate.
[Working UDT example](https://github.com/ChristianEngel19820128/SonecBot/blob/e849b1d2909be90e301eadcef1a2d811d2941298/source/sonec/math.agc#L167-L175) · [Open evidence](TODO.md)

### LANG-005 — Make fractional arithmetic explicit
**Code-reviewed / developer-tested project change:** Prefer `1000.0 / Span` rather than `1000 / Span` when a fractional quotient is required; choose a suitable result type and guard against zero where relevant. Do not assume the float assignment target or a later `* 1.0` necessarily determines intermediate arithmetic. Nested expressions and integer/float combinations remain unisolated.
[Timing and frame rates](topics/timing-and-frame-rates.md#3-keep-calculations-floating-point-when-fractions-matter) · [Open evidence](TODO.md)

## Frequent implementation pitfalls

- **Manual drawing (Locally tested / Code-reviewed):** In the tested Jetfire pool, sprites hidden with `SetSpriteVisible(SpriteID,0)` did not appear when drawn with `DrawSprite`; setting visibility to 1 corrected it. Keep sprites visible during manual draw; if using automatic Render/Sync afterward, consider hiding them after manual draw to avoid duplicate rendering. A manual Swap-only path differs. Do not infer cross-platform visibility semantics without a targeted test. [Failing pool](https://github.com/ChristianEngel19820128/SonecBot/blob/f6632cec1510ae1b0fd058de884bf85aafb47549/source/sonec/jetfire.agc#L60) · [Correction](https://github.com/ChristianEngel19820128/SonecBot/commit/3bdbf8b8ffda93060b9b9388bcfa2409805a2c8c) · [DrawSprite documentation](https://appgamekit.com/documentation-studio/Reference/Sprite/DrawSprite.htm).
- **Timing (Code-reviewed / local visual tests):** A timer gate can skip updates at high FPS; use actual elapsed time for time-based motion and check whether per-update random attempts depend on frame rate. [Timing reference](topics/timing-and-frame-rates.md).
- **Custom collision (Code-reviewed / selected local tests):** Never apply a scale twice to already scaled dimensions; update custom hit geometry when visual scale changes if contact should follow it. [Collision reference](topics/collision-and-sprite-scaling.md).
- **Input (Locally tested / Code-reviewed):** Keep recovery menu controls independent of remappable gameplay keys; consume the opening input before capture. [Keyboard reference](topics/keyboard-input-and-rebinding.md).
- **Platform boundaries (Locally tested / Code-reviewed):** Do not assume desktop quit, storage or input behavior transfers to HTML5. [Persistence](topics/html5-persistence-and-settings.md) · [Browser exit](topics/browser-exit-vs-desktop-quit.md).

## Select further reading

Use the linked topic for each affected subsystem, [rendering and pixel scaling](topics/rendering-and-pixel-scaling.md) for visual issues, and [testing methodology](topics/testing-methodology.md) for claims and comparisons. During migration, [TODO.md](TODO.md) retains the full candidate and evidence inventory, including particle performance, array compaction, audio and HTML5 observations. Do not load it routinely for unrelated tasks. New findings require evidence and scoped approval; see [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md).
