# HTML5 and browser boundaries

Read before browser export, storage, input, application exit, debugging or browser-specific tests. Desktop success does not establish HTML5 or hosted-embed success.

## WEB-001 — Select storage backend by platform

**Locally tested / Code-reviewed.** The reference project uses `GetDeviceBaseName() = "html5"` to select `SaveSharedVariable` / `LoadSharedVariable`, otherwise file APIs. Keep a versioned logical data contract independent of storage; initialize defaults, validate a complete temporary record, then apply it. Separate settings groups where appropriate. Preserve invalid or unknown-version data unless an explicit migration policy authorizes replacing it.

Test restart on Windows, reload on local Apache, and hosted embed separately. Origin, browser storage policies and privacy settings may matter; write-failure reporting and automatic migration are not established.
[Persistence article and source examples](../topics/html5-persistence-and-settings.md) · [Input reference](input.md)

## WEB-002 — Do not equate browser exit with desktop quit

**Code-reviewed / developer-reported browser observation.** The custom SonecBot ESC wrapper returns 1 only on Windows and the menu QUIT handler is platform-gated. Crystals has an earlier documented correction. Do not interpret that custom wrapper as an AGK rule that ESC itself is invalid in HTML5. Design browser navigation, restart and return-to-title separately from application termination; do not assume closing a game loop closes its tab or iframe. Exact historical exception and environment were not recorded.
[Browser exit article and both pinned implementations](../topics/browser-exit-vs-desktop-quit.md)

## WEB-003 — Controller index and activation delay

**Locally tested in one reported setup.** The developer reported an index-1 workaround in HTML5, initial controller interaction and approximately 2–3 seconds of startup latency. Do not hard-code index 1 or a startup delay as a universal requirement. Verify AGK version, browser, controller, index mapping and activation timing in the target context; broader portability is open.
[Original observation](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/c7d062db04ac4dcf2053a54c7b3b97e8de6dd885/TODO.md#L65)

## WEB-004 — Confirm the current export is actually running

**Developer observation; controlled reproduction open.** Old scripts/assets reportedly survived file replacement during XAMPP/Apache iteration. Before diagnosing a code regression, verify build identity and origin; consider DevTools Disable cache and a hard reload as diagnostic steps, not a guaranteed fix. Compare identifiable old/new builds and record browser, cache conditions and reload method.
[Original observation](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/c7d062db04ac4dcf2053a54c7b3b97e8de6dd885/TODO.md#L67)

## WEB-005 — Browser shortcuts can conflict with game diagnostics

**Developer observation.** Function/debug keys used in Windows sometimes invoked browser actions instead. Choose and test alternative controls for browser builds; do not assume interception is possible everywhere. The exact affected keys and browser/device scope remain open.
[Original observation](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/c7d062db04ac4dcf2053a54c7b3b97e8de6dd885/TODO.md#L68)

## Performance and audio

For HTML5 draw/update/emit measurements, resource construction and limitations see [performance](performance.md) and [sprites and resources](sprites-and-resources.md). CSV was blocked in the reported diagnostic runs; do not infer universal file/export restrictions. For overlapping sound observations see [audio](audio.md). Record the real export revision, browser and hardware when relevant.
