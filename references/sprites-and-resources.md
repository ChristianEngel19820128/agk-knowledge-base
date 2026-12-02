# Sprites and resources

Read when loading repeated assets, constructing transform pools, sharing images, or changing sprite ownership/cleanup. Scope: custom Tier 1 resource management and developer-tested HTML5 particle experiments.

## RES-001 — Share an image when creating many sprites from the same asset

**Locally tested / Code-reviewed.** Prefer loading the common image once and using `CreateSprite(ImageID)` for variants that can share it. Track the image owner separately from the sprite owners.

Illustrative initialization (check failures and record ownership in production):

~~~agk
ImageID = LoadImage("smoke.png")
SpriteID = CreateSprite(ImageID)
~~~

Delete owned sprites before deleting the shared image. A flat ID lookup table is non-owning: do not delete the same sprite through the owner and the lookup table. On partial construction failure, clean up successfully created resources, clear IDs/tables, and retain a safe fallback. The source also validates asset dimensions before building the shared pool.

**Measured L/M:** same 100×100 image, 44 sizes × 12 angles (528 variants), same lean draw algorithm. Repeated LoadSprite vs one LoadImage + CreateSprite: build 391 → 6 ms (~65.2× faster); mean draw 2.99 → 2.96 ms/frame (no clear ongoing gain); coarse reported RAM 300 MB in both. This is a local startup result, not a proof of GPU-memory equivalence, texture deduplication or lifetime internals.
[Setup and cleanup](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/source/sonec/smoke.agc#L93-L256) · [Tested L/M revision](https://github.com/ChristianEngel19820128/SonecBot/commit/7e7df0e304e16053d92aa9a6fd3d3be856a3fd74)

## RES-002 — Transform pools are a conditional optimization

**Locally tested / Code-reviewed.** Precompute reusable size/angle variants when acceptable visual quantization allows avoiding repeated transformation calls. Keep per-draw dynamic values such as position and alpha current. Compare with a *lean exact-transform* path using the same texture source and pool allocation; see [performance reference](performance.md).

A 2,640-sprite idle pool did not measurably increase steady-state draw time in the tested B/D comparison (3.80 vs 3.78 ms/frame). The first active pool was slower; allocation alone does not establish a draw benefit. The lean pool J beat lean exact K by 0.32 ms/frame locally (3.04 vs 3.36). A smaller pool and smaller/different texture source did not clearly improve draw time (J/L 3.04 vs 3.06); factors changed together.

**Use when:** the visual step size is acceptable, lookup and transition logic are inexpensive, and build time/resource ownership are controlled.
**Avoid when:** exact continuous transforms, collision geometry or visual quality require precision, or the pool costs more than a lean direct path. Check out-of-range indices, failed creation, fallback transforms, rebuild/cleanup and visible output.
[Idle pool control](https://github.com/ChristianEngel19820128/SonecBot/commit/3c46ba8e7bc83e820d119f5d0a82e7365bd07395) · [Lean comparison](https://github.com/ChristianEngel19820128/SonecBot/commit/d51f3834088d34cdb71e0ed14730665bec9ec206) · [Smaller pool comparison](https://github.com/ChristianEngel19820128/SonecBot/commit/65c19c02574bc611785f17049239270ba0208b4b)

For visibility requirements during manual drawing see [rendering](rendering.md). Tests were developer-reported 60-second HTML5 diagnostics around 60 FPS on 29 November 2026; version/hardware not consistently recorded. No isolated GPU timing or memory-release measurements. [Complete A–Q record](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/TECHNICAL.md#L630).
