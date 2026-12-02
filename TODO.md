# AGK Knowledge Base — Open work

**Updated:** 2 December 2026  
**Current focus:** Final acceptance of the reference-first organization: verify navigation, stable IDs, evidence boundaries and removal of transitional migration notices; prepare the six-point external-agent handover for O3. AGENTS.md changes still require explicit organizational approval. O3 itself belongs to the separate SonecBot organization workflow.

This file tracks unresolved work only. Current guidance is in [AGK-CORE.md](AGK-CORE.md) and the [technical references](README.md#technical-references). The [complete pre-cleanup inventory and historical test records](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/fe438835e4fb7814e6dbc64605894b102fe1e25e/TODO.md) remain available in Git. Do not treat historical tasks as current instructions.

## Open investigations

The following are candidates, not authorized tests or implementation tasks. Select only when a concrete need arises. Previously accepted results remain valid within their tested scope; do not repeat them routinely. Work status is independent of evidence status (see [CONTRIBUTING.md](CONTRIBUTING.md)).

| Candidate | Work / evidence | Remaining question or next discriminating check |
| --- | --- | --- |
| [LANG-003](AGK-CORE.md#lang-003--assign-function-results-before-returning): return expressions | Backlog / confirmed specific endfunction failure, broader restriction open | If needed, isolate endfunction vs exitfunction, built-in vs user-defined calls, expression variants and compiler version. Consider analyzer guidance only after verification. |
| [REND-001](references/rendering.md#rend-001--manual-drawsprite-and-visibility): manual draw visibility | Backlog / local fix confirmed, cross-platform semantics open | Compare visible/hidden at draw and afterwards, Swap-only vs Render/Sync, visual output and duplicate drawing. |
| [LANG-002](AGK-CORE.md#lang-002--avoid-reserved-or-ambiguous-identifiers): identifier conflicts | Backlog / Lower and Upper confirmed; Left, Right, Mid evidence missing | Recover exact diagnostics or test the unconfirmed names independently, with case and typed declarations. |
| [LANG-004](AGK-CORE.md#lang-004--use-proven-parameter-patterns): scalar ref | Backlog / grouped UDT confirmed; scalar restriction unverified | Recover earlier diagnostic or isolate integer, float and string ref parameters, distinguishing arrays and UDTs. |
| [LANG-001](AGK-CORE.md#lang-001--do-not-assume-max-is-available): Max() | Backlog / local failure and alternative confirmed | Verify version/API availability and documented alternatives only if a broader claim is needed. |
| [MATH-001](references/math-and-timing.md#math-001--fractional-arithmetic-and-precomputed-reciprocals): fractional evaluation | Backlog / code-reviewed example, language semantics open | Isolate operand and target types, parentheses, nested constants, odd/even/negative inputs; record actual outputs. |
| [MATH-002](references/math-and-timing.md#math-002--negative-random-bounds-and-centering): negative bounds | Backlog / hypothesis, evidence missing | Recover historical source and isolate random range vs centering changes. |
| [Audio](references/audio.md) | Backlog / observations and proposal | AUDIO-001: isolate overlapping-effects crackle, levels, instances and browser vs Windows; AUDIO-002: identify loop production/export conditions; AUDIO-003: inventory event owners and duplicate triggers before proposing implementation. |
| [HTML5](references/html5.md) | Backlog / local observations, portability open | WEB-003: controller index/activation delay; WEB-004: identifiable old/new export and caching; WEB-005: affected browser shortcut keys and alternatives. |
| [Multipart ownership](references/collision.md#coll-004--multipart-object-ownership) | Backlog / local project implementation, transfer unreviewed | Select a narrow transferable movement/turret/collision example from the pinned Alpha-Walker implementation. |
| Turret projection without extra sprite | Backlog / evidence missing | Recover actual source and projection math; [historical candidate](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/fe438835e4fb7814e6dbc64605894b102fe1e25e/TODO.md#L71). |
| Additional Crystals findings | Backlog / evidence missing | Inspect [source provenance](references/source-projects.md) and identify concrete transferable findings; no forced article. |

## Deferred or conditional validation

- [Performance](references/performance.md), [arrays](references/arrays-and-data-types.md), [resources](references/sprites-and-resources.md): isolate remaining cost/variance, numerical and rare fallback behavior, GPU/memory ownership and release measurements only if needed. Test transfer to another subsystem separately; cloud and Jetfire were candidates at the Smoke snapshot, not an instruction to change either. Flash indices and Flame collision constrain transfer.
- [Timing](references/math-and-timing.md): matched frame pacing/movement tests, HTML5 comparison and update-rate-dependent spawn distribution/difficulty when required.
- [Rendering](references/rendering.md): other GPU/display/browser conditions and measured presentation timing.
- [Collision](references/collision.md): growing flame behavior for other targets, multi-target overlap, fast projectile tunneling and native shape comparison; separate geometry from balancing.
- [Input](references/input.md) / [HTML5](references/html5.md): gamepad remapping awaits actual implementation evidence; broader device/layout/browser/storage/hosted embed compatibility, failed-write reporting and future schema migration as needed. Historical browser exit exception remains unidentified.
- Sky/cloud cylinder technique: identify the unspecified source project, verify access/license and implementation before extracting guidance; [historical candidate](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/fe438835e4fb7814e6dbc64605894b102fe1e25e/TODO.md#L72).
- Other historical projects (Subspace, Blizz, Clone): confirm source availability, licenses, revisions and actual test evidence before use; see [source provenance](references/source-projects.md).

New candidates: follow [CONTRIBUTING.md](CONTRIBUTING.md). No source-project changes or new AGK runtime tests are authorized by this list.
