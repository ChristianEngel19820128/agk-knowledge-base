# Performance and hot paths

Read before optimizing frequently executed Tier 1 loops, sprite rendering, particle updates or emission. These findings are conditional on measured workloads, not general AGK engine speed rules. For storage or asset ownership see [arrays and data types](arrays-and-data-types.md) and [sprites and resources](sprites-and-resources.md).

## PERF-001 — Isolate custom overhead before blaming the engine

**Locally tested / Code-reviewed.** An original active transform pool was slower than exact drawing. The lookup-only variant E reproduced the extra cost while still drawing exact transforms. Compare idle allocation, active lookup and equivalent draw paths separately.

Selected local comparisons (means in ms/frame):
| Variants | Smoke draw | Interpretation |
| --- | ---: | --- |
| B / C / D | 3.80 / 5.90 / 3.78 | idle allocation not a measurable draw penalty |
| C / D / E | 5.88 / 3.94 / 6.65 | lookup path reproduced overhead |
| D / E / F | 4.02 / 6.84 / 6.24 | flat IDs + fixed inputs improved lookup bundle |
| D / J / K | 4.34 / 3.04 / 3.36 | lean pool vs lean exact; both faster than generic exact path |

In the last run J/K sum of draw, update and diagnostic emission was 5.72/6.02 ms. K is the fairer control for J than the older generic D. Do not attribute the entire D→J gain to sprite pooling. Preserve negative results.
[Lookup control](https://github.com/ChristianEngel19820128/SonecBot/commit/471b2c3c058cd049878f249717dbed346bcbee19) · [Flat lookup](https://github.com/ChristianEngel19820128/SonecBot/commit/c07765a762eb41c3345f752b869797980abfe992) · [Lean control](https://github.com/ChristianEngel19820128/SonecBot/commit/d51f3834088d34cdb71e0ed14730665bec9ec206)

## PERF-002 — Hoist work out of hot loops

**Locally tested / Code-reviewed.** When a mode or input is constant across the loop, consider dispatching once before the loop, using a dedicated lean path, precomputing invariant values and avoiding repeated generic helpers. Keep equivalent behavior and a safe fallback; do not duplicate large code paths without measurable benefit.

Age-threshold caching avoids repeated transform lookup between transitions. Incremental size/angle schedules advance precomputed indices; this is approximate around quantization boundaries, not exact continuous animation. H/I/J and lean exact K illustrate combined custom-path improvements. Compare cached vs uncached, exact vs quantized, and lean vs generic separately.
[Cache comparison](https://github.com/ChristianEngel19820128/SonecBot/commit/e42c900f5d8d5b8fb5bb8f877312df99d7928411) · [Incremental steps](https://github.com/ChristianEngel19820128/SonecBot/commit/0da42efa2d9eb9d246deef4da5ce30d8704da561) · [Lean loop](https://github.com/ChristianEngel19820128/SonecBot/commit/d0e2840ff0798df80c94c2455650264aefe8977d)

## PERF-003 — Calculate only what the selected path consumes

**Locally tested / Code-reviewed.** Smoke N omitted continuous angle calculation when the incremental pool did not consume it; the exact/cache fallback reconstructs the angle from initial angle, angular speed and age. J/N update 2.23 → 1.94 ms/frame (-13.0%). A translated Float32 check recovered integer age for all 2,027,250 valid age/lifetime combinations in 1800–2700 ms; not an AGK runtime test. Rare fallback was not deliberately forced in the developer run.

Use when the primary path demonstrably does not need the value and the fallback can recover it. Avoid if another consumer depends on the continuously updated field.
[Update](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/source/sonec/smoke.agc#L591-L609) · [Fallback](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/source/sonec/smoke.agc#L829-L835) · [Tested revision](https://github.com/ChristianEngel19820128/SonecBot/commit/9b50cf13533e0cfc88af80b4d00146290106681c)

## PERF-004 — Precompute reciprocals of immutable nonzero values

**Locally tested / Code-reviewed.** O stores `InvLifetimeMs = 1.0 / LifetimeMs` at birth and uses `AgeMs * InvLifetimeMs` rather than dividing each update. Retain integer expiry and absolute-time movement. N/O mean update 1.97 → 1.89 ms/frame; emission 0.43 → 0.44. The small gain needs repetitions to separate it from noise.

Do not assume bit-identical results: the translated Float32 model found maximum fraction error about 5.96e-8, some alpha differences of one unit and sampled size/angle differences up to one step per dimension. Exact age reconstruction succeeded within the tested domain. Not exhaustive AGK runtime equivalence. Guard zero/invalid inputs and retain original arithmetic if threshold decisions require exact equivalence.
[Source](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/source/sonec/smoke.agc#L611-L630) · [Tested revision](https://github.com/ChristianEngel19820128/SonecBot/commit/cc80363ff1a8059ba10031f54ebc9dfbef04a1a9)

## PERF-005 — Profile the complete lifecycle and validate real gameplay

**Locally tested / Code-reviewed.** The [dense array experiment](arrays-and-data-types.md#data-001--dense-arrays-for-independent-live-objects) reduced diagnostic update/draw/emission means. Ordinary gameplay Original/Q, however, was not a matched comparison:

| Metric | Original | Q |
| --- | ---: | ---: |
| Smoke births per measured second | 17.29 | 21.42 |
| Mean smoke update / draw / real emission (ms) | 0.53 / 0.73 / 0.06 | 0.46 / 0.77 / 0.05 |
| Sum (ms) | 1.32 | 1.28 |
| Mean / max frame (ms) | 22.47 / 60 | 23.08 / 78 |
| Frames above 50 ms | 6 | 60 |

Different rounds, workloads, durations, assets and birth rates prevent isolated cost or overall FPS claims. Functional acceptance is not proof of improved performance. V3 diagnostic emission differs from instrumented real emission. No production adoption at this source revision.
[Gameplay comparison](https://github.com/ChristianEngel19820128/SonecBot/commit/22f32b533e30076a149d86abe08714d7b775f0bf)

## Measurement rules

- State baseline, changed factors, absolute costs and workload. Measure update, draw, emission, build time and frame intervals separately; do not double-count nested timers.
- Compare matching workloads and report mean plus peak/tail behavior. CPU draw timing is not isolated GPU timing.
- The A–Q diagnostic runs were approximately 60 FPS, 60 seconds, HTML5; developer reported AGK compile and B03 28/28 + B03e 72/72 on the relevant revisions. Browser/AGK versions and hardware were not consistently recorded. CSV blocked; no frame-identical load, statistical confidence intervals or isolated GPU/heap-release measurements.
- Translated numerical and deletion checks supplement, but do not replace, AGK compile and visual/runtime checks. Repeat existing accepted tests only when a specific change or evidence requirement warrants it.

[Complete pinned A–Q record](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/TECHNICAL.md#L630) contains all individual timings, failed variants, test results and limitations. [Testing methodology](../topics/testing-methodology.md) provides general evidence guidance. No new experiments were run for this reference.
