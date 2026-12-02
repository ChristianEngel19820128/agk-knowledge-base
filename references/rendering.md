# Rendering

Read when changing sprite visibility, manual/automatic drawing, rendering order, synchronization, pixel placement or visual diagnostics.

## REND-001 — Manual DrawSprite and visibility

**Locally tested / Code-reviewed.** A Jetfire sprite pool created with `SetSpriteVisible(SpriteID,0)` lost all four visible streams despite 331/331 state tests passing. Changing visibility to 1 corrected the reported regression. Keep the sprite visible at the manual draw call in the tested pattern.

The developer distinguishes two paths: with automatic Render/Sync afterward, hide manually drawn sprites *after* manual drawing if necessary to avoid a second draw; with a purely manual Swap-only path, that hiding step is not required for the same purpose. These are contextual recommendations, not an isolated cross-platform API guarantee. The official DrawSprite documentation discusses hiding before Render/Sync; the exact visibility-at-call behavior needs a minimal comparison.

~~~agk
SetSpriteVisible(SpriteID,1)
DrawSprite(SpriteID)
// If automatic rendering follows, manage visibility to avoid a second draw.
~~~

**Check:** correct visibility when drawn, no duplicate automatic draw, intended order, and visual acceptance (not only state tests). Correction accepted on 1 December 2026: four streams visible, 9/9 developer checks, 400/400 self-tests, 33 sprites, no fallbacks. Exact platform/AGK version not recorded.
[Failing pool](https://github.com/ChristianEngel19820128/SonecBot/blob/f6632cec1510ae1b0fd058de884bf85aafb47549/source/sonec/jetfire.agc#L60) · [Visibility fix](https://github.com/ChristianEngel19820128/SonecBot/commit/3bdbf8b8ffda93060b9b9388bcfa2409805a2c8c) · [Accepted revision](https://github.com/ChristianEngel19820128/SonecBot/commit/71ca85b3025f7bdb7bdeb02221ca1816f224172f) · [Official DrawSprite documentation](https://appgamekit.com/documentation-studio/Reference/Sprite/DrawSprite.htm)

## REND-002 — Distinguish visual artifacts from simulation errors

**Locally tested / Code-reviewed / Hypothesis.** Existing [rendering and pixel scaling topic](../topics/rendering-and-pixel-scaling.md) is the detailed reference for:

- VSync requests vs measured synchronization; renderer comparisons are specific to the tested Windows GPU/display.
- Fractional virtual-to-physical scaling and pixel snapping of a temporary draw position, not simulation/collision state.
- Bright sprite edges amplifying perceived shimmer; separate asset changes from timing and renderer changes.

Read the linked topic for evidence and conditions before changing renderer, timing, coordinates or assets. For frame-dependent motion see [timing](../topics/timing-and-frame-rates.md).

## REND-003 — Preserve rendering semantics when optimizing

Quantized sprite pools, dense arrays and shared images must retain intended visual output. Ordered removal retains survivor order but append can change birth order and alpha blending. Use [sprite resource patterns](sprites-and-resources.md) and [array patterns](arrays-and-data-types.md) for their concrete constraints. Validate rare fallbacks and visual output separately from state tests; compare a lean exact draw path before attributing speedups to pooling.
