# Input and safe rebinding

Read when implementing menus, configurable keys, modal capture, controller input or input persistence. The following tested patterns are project-level design choices, not universal AGK requirements.

## INPUT-001 — Preserve a recovery path

**Locally tested / Code-reviewed.** Keep essential menu navigation independent of remappable gameplay movement. Otherwise duplicate gameplay assignments can trigger opposing menu actions on a single press. Show conflicts explicitly; rejecting, swapping or allowing duplicates is a separate design decision.

In the tested implementation, fixed keyboard/pad navigation remained usable when gameplay bindings conflicted. The particular fixed keys and supported layouts are not universal.
[Keyboard article: recovery navigation and duplicate detection](../topics/keyboard-input-and-rebinding.md)

## INPUT-002 — Modal capture must not consume its opening input

**Locally tested / Code-reviewed.** Enter an unarmed capture state; wait for release of the opening confirmation input; allow cancel; accept only the intended input set; suppress ordinary navigation during capture. Keep capture whitelists separate from validation of legacy/default bindings. Reset only the requested category of settings.

Initialize the new screen's visual state in the same transition frame to avoid stale highlight rendering, as in the tested OPTIONS correction.
[Keyboard article: capture, defaults and visual regression](../topics/keyboard-input-and-rebinding.md)

## INPUT-003 — Validate and persist bindings without losing access

**Locally tested / Code-reviewed.** Initialize safe defaults, parse into a temporary record, validate before applying, preserve essential recovery actions, and do not silently overwrite malformed or future-version data. See [HTML5 persistence](html5.md#web-001--select-storage-backend-by-platform) for the storage design.

Reported tests cover Windows, local HTML5/Apache and an itch.io Draft embed; exact AGK/browser versions and complete device matrix were not recorded. Full gamepad remapping (including axes/triggers), other layouts and broader compatibility were not established by the keyboard tests.

## Controller and browser boundaries

See [HTML5 reference](html5.md) for the reported controller index/activation workaround and browser shortcut conflicts. Do not generalize a single setup or assume a proposed gamepad mapping has been implemented.
