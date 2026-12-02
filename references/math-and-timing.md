# Mathematics and timing

Read when implementing motion, timers, event probabilities, fractional calculations or time-dependent animation. Scope: Tier 1 arithmetic precautions and custom game logic; no general engine defect is established.

## TIME-001 — Separate elapsed time from update cadence

**Code-reviewed / locally tested (visual).** A strict 10 ms timer gate can skip movement updates at 120 FPS (~8.3 ms/frame), while usually permitting updates at 60 FPS (~16.7 ms/frame). Use elapsed time for movement; select fixed-step or every-positive-elapsed update according to the simulation's requirements. Distinguish wall time from virtual game time (e.g. pause-aware age).

The tested every-update variant appeared calmer at 120 FPS, but edge contrast also affected perceived motion. Do not remove all gates or infer a single cause of jitter.
[Timing topic](../topics/timing-and-frame-rates.md) · [A/B experiment](../experiments/frame-update-comparison.md)

## TIME-002 — Per-update random attempts depend on update frequency

**Code-reviewed / Hypothesis for gameplay effect.** With a fixed attempt probability p per update, expected attempts per second rise with update frequency. A cooldown can cap successful spawns without normalizing attempts. If time-independent probability is required, consider a fixed attempt cadence or elapsed-time probability; preserve the intended difficulty. Actual spawn distributions were not measured in the reference game; this investigation is deferred.
[Timing topic, random spawning](../topics/timing-and-frame-rates.md#4-random-spawning-can-depend-on-update-rate)

## MATH-001 — Fractional arithmetic and precomputed reciprocals

Use [LANG-005](../AGK-CORE.md#lang-005--make-fractional-arithmetic-explicit) for explicit float operands and [PERF-004](performance.md#perf-004--precompute-reciprocals-of-immutable-nonzero-values) for the tested reciprocal optimization and its numerical limits. Do not assume reassociation, a later float multiplier or the destination type makes intermediate arithmetic equivalent.

**Open validation:** compare integer and float inputs (odd, even and negative), `mx / 2`, `mx / 2.0`, `mx * 1.0 / 2`, `(mx / 2) * 1.0`, nested constants and float assignment targets. Record compiler version, platform, types and outputs. No isolated evaluation rule has been established.
[Original candidate](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/c7d062db04ac4dcf2053a54c7b3b97e8de6dd885/TODO.md#L69)

## MATH-002 — Negative random bounds and centering

**Open candidate / Hypothesis.** Historical notes mention negative random ranges and 0-degree centering. Several variables changed during a successful test; the cause is unknown. Do not claim that negative bounds or Random are defective. Recover the exact source and isolate one variable before adopting any workaround.
[Original candidate](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/c7d062db04ac4dcf2053a54c7b3b97e8de6dd885/TODO.md#L70)
