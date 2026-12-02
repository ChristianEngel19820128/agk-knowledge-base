# Audio: observations and investigation reference

Read when investigating overlapping sound effects, loop production or event-based playback. Current entries are reported observations or design proposals, not established AGK audio rules. No independently verified source revision or isolated test is available for these candidates.

## AUDIO-001 — Overlapping HTML5 effects and crackling

**Developer observation / Hypothesis.** Occasional crackling was reported with overlapping effects. Summed volume/clipping, instance overlap and browser audio are possible causes; none has been isolated. Do not label this an engine bug or assume ducking or limiting instances fixes it.

For a concrete investigation, reproduce a known combination of sounds; record browser/hardware, compare individual sample level and combined playback, vary one factor and compare Windows. Inspect instance APIs and the application's sound triggers. Record whether limiting/ducking helps only after a controlled test.
[Original observation](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/c7d062db04ac4dcf2053a54c7b3b97e8de6dd885/TODO.md#L63)

## AUDIO-002 — Loop production and actual loop boundaries

**Developer experience; general rule unverified.** Aligning MIDI notes/events at the beginning of a loop and using one silent bar at its end helped the developer's intended loop production. Do not require a silent bar in every loop.

Record the DAW/MIDI tool, tempo/meter, export settings, encoded pause, audio tails, actual loop boundaries and playback settings. Compare otherwise identical exports and listen for the intended transition.
[Original observation](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/c7d062db04ac4dcf2053a54c7b3b97e8de6dd885/TODO.md#L64)

## AUDIO-003 — Assign sound events to an explicit owner

**Design decision / proposal.** Consider triggering a shared sound from the function that owns the corresponding event rather than duplicating triggers across individual actors. Inventory existing triggers and ensure one intended playback per event; decide explicitly whether simultaneous distinct events should overlap. This is a proposed architecture, not a tested remedy for crackling or a verified project change.
[Original candidate](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/c7d062db04ac4dcf2053a54c7b3b97e8de6dd885/TODO.md#L73)

Use these entries to select an investigation when needed; no new tests are required merely to retain the observations.
