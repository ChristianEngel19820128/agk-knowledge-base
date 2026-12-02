# Arrays and data types

Read when choosing array storage, passing grouped data, changing iteration/removal or optimizing nested data access. See [AGK Core](../AGK-CORE.md) for language pitfalls. These are Tier 1 implementation patterns, not claims about undocumented engine internals.

## DATA-001 — Dense arrays for independent live objects

**Locally tested / Code-reviewed.** For short-lived independent objects without external index handles, consider appending active objects with `Insert` and removing expired objects with ordered `Remove`, instead of scanning for the first disabled slot and traversing inactive entries on every update and draw.

When removing at the current index, do not advance it: the next element has shifted into that position. `Length` is used as the last index in the tested code.

Illustrative AGK-style pattern (application-specific expiry/update functions omitted):

~~~agk
i = 0
while i <= Particles.Length
    if IsExpired(Particles[i]) = TRUE
        Particles.Remove(i)
    else
        // Update the surviving element.
        i = i+1
    endif
endwhile
~~~

Append at birth; release any per-object resources before removal. Test empty arrays, removal of first/last/consecutive/all elements, and preservation of survivor order.

**Use when:** objects own their own state, do not require stable numeric indices, and ordering constraints permit new objects at the end.
**Avoid or redesign when:** other structures store array indices, resource ownership or collision references depend on slots, or birth/draw order is significant. Ordered removal retains survivor order but append differs from first-free insertion; alpha blending and random-color assignment can change. Do not assume AGK uses linked lists or constant-time removal.

**Measured P/Q:** HTML5 diagnostic means (ms/frame) update 1.80 → 1.69, draw 3.02 → 2.82, emission 0.43 → 0.20; sum 5.25 → 4.71 (-10.3%). This is a combined change, not isolated Remove cost. Visual/function acceptance reported. A translated test of all 131,071 deletion patterns for lengths 0–16 passed; not an AGK runtime test. No peak-frame benefit established.
[Insertion](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/source/sonec/smoke.agc#L510-L551) · [Dense update](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/source/sonec/smoke.agc#L655-L673) · [Tested revision](https://github.com/ChristianEngel19820128/SonecBot/commit/da570885e3213c077c24cc69a4e368e235a0024a) · [AGK array documentation](https://appgamekit.com/documentation/guides/arrays_005.htm)

## DATA-002 — Direct fields for measured hot-path access

**Locally tested / Code-reviewed.** In Smoke P, four immutable origin/velocity components were copied into direct float fields at birth, replacing nested reads in the hot loop. Preserve a clear owner for the values and the original arithmetic; output position remained nested.

O/P mean update 1.87 → 1.80 ms/frame; emission 0.43 → 0.45 ms/frame in the J/N/O/P run. Four extra floats added 16 bytes of payload per particle; actual engine allocation and individual access costs were not measured. Small gains are not statistically isolated.

**Use when:** profiling identifies a repeated read of immutable data and the extra storage is acceptable.
**Avoid when:** values can change independently, duplicated state could become stale, or there is no measured bottleneck. Do not flatten every type indiscriminately.
[Birth and update code](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/source/sonec/smoke.agc#L510-L653) · [Tested revision](https://github.com/ChristianEngel19820128/SonecBot/commit/f2b906880323700cb3f21e301ba5834ccfe67793)

## DATA-003 — Grouped mutable outputs

Use a typed UDT passed by reference when several related outputs need to be updated together. For scalar ref restrictions and a compiled signature, see [LANG-004](../AGK-CORE.md#lang-004--use-proven-parameter-patterns). Do not treat the reported scalar restriction as established.

## Transfer limits

Cloud and Jetfire first-free/Enabled implementations were candidates at the pinned Smoke revision, not proof of gains in other systems. Flash had external index bindings; Flame had gameplay collision semantics. Inspect the current project before applying a storage change.
[Cloud source](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/source/sonec/cloud.agc#L97) · [Jetfire source](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/source/sonec/jetfire.agc#L72)

All performance figures come from developer-reported SonecBot tests on 29 November 2026; AGK/browser version and hardware were not consistently recorded. See [performance reference](performance.md) for measurement limitations and [full technical record](https://github.com/ChristianEngel19820128/SonecBot/blob/4f7cf52d12770fac9bfdddb5038572182a5da70b/TECHNICAL.md#L630) for the complete history.
