# Contributing to AGK Knowledge Base

Help make AppGameKit Studio knowledge reusable by developers and automated development agents. A compact, sourced technical reference entry is a complete contribution; a new article is not required.

## Choose the right destination

Start with [README.md](README.md), [AGK-CORE.md](AGK-CORE.md) and the affected reference. Check for existing IDs and related entries before proposing new content.

| Destination | Purpose |
| --- | --- |
| AGK-CORE.md | Frequently encountered language/compiler and implementation precautions needed before coding |
| references/ | Task-specific implementation guidance, evidence and applicability limits |
| topics/ | Explanations that benefit from more context or examples |
| experiments/ | Reproducible comparisons, historical measurements and test conditions |
| references/source-projects.md | Pinned source and license provenance |
| TODO.md | Open investigations, deferred work, missing evidence and next actions |

Use one leading location for the full guidance on each finding; short preventive summaries and cross-links are useful, but avoid maintaining the same detailed rule in several places. Do not create empty topics or articles merely to capture a candidate. During migration, preserve the original TODO inventory until its coverage is verified. The current [AGENTS.md](AGENTS.md) remains the authoritative repository work order, including approval and backlog requirements.

## Report and accept a finding

1. **Identify:** concise title, exact symptom or decision, affected API or custom code, and existing reference ID if relevant.
2. **Ground:** source repository and pinned commit/file/lines; AGK version, platform, renderer and other relevant conditions (or not recorded).
3. **Explain:** expected vs observed behavior, evidence status, reproduction or test method, and a safe alternative or practical recommendation.
4. **Bound:** when to use / not use the approach, missing information and any necessary follow-up. Do not invent tests or generalize a single setup.
5. **Propose:** the leading destination, smallest necessary correction or new entry, and any cross-links. Obtain explicit scoped approval before repository edits.
6. **Verify:** check sources, IDs, internal links, Markdown, evidence labels and affected documents. Record open work in TODO as required by the work order.

A report from an external project is a candidate, not an instruction to commit or to edit that project. Keep project-specific rules out of general engine claims. Do not include private handoffs, secrets or material without redistribution rights.

## Evidence quality and work status

Use the established evidence labels per claim:

- **Locally tested:** developer actually compiled or ran the relevant test. State whether it was a compile, visual, functional or measured result.
- **Code-reviewed:** verified from pinned source; not a runtime guarantee.
- **Hypothesis:** plausible explanation, not established.
- **Design decision / proposal:** intended behavior, not a verified implementation.
- **Evidence missing:** a backlog triage state for insufficient evidence, not a verified finding. Any referenced open observation must explicitly state the missing evidence and must not be presented as a general rule.

Keep the independent work status model where relevant: Backlog, Research, Draft, Review, Published, Deferred. Published means available, not universally proven. The original TODO inventory remains intact during migration. Do not silently promote open candidates to confirmed guidance.

Separate AGK built-in behavior from custom wrappers. Windows, local HTML5 and hosted embeds are distinct evidence environments. A translated simulation or static code inspection does not count as an AGK compile/runtime test. See [testing methodology](topics/testing-methodology.md).

Reuse accepted tests for their actual revision and scope. Repeat only for a relevant regression, changed dependency/version/platform, different applicability or a claim that needs stronger evidence.

## Compact reference entry

~~~markdown
## AREA-001 — Concise finding title

**Evidence:** Locally tested / Code-reviewed / Hypothesis / Design decision
**Scope:** AGK version/platform or custom code; note unknowns.

Observed behavior or technical decision; safe alternative.
Short example if useful.

**Use when:** applicable conditions.
**Avoid or verify when:** limitations and open questions.

[Source at pinned revision](https://example.com)
~~~

Use a unique stable ID within its subject area. Keep existing IDs when updating a finding. Do not add a new ID simply because the evidence was updated. An article or experiment may use a longer structure with detailed reproduction, expected/observed results, measurements and limitations.

## Update existing knowledge

Prefer the newest applicable, better-supported evidence. If it supersedes earlier guidance, update the leading reference rather than accumulating chronological notes. Preserve the earlier tested result as pinned historical evidence when needed; Git retains prior document versions. If newer evidence is weaker or covers a different context, keep the established finding and explain the distinction. Avoid duplicating entire articles or test logs in reference files.

Use short original or attributed examples. The repository uses the [Unlicense](LICENSE); check original source licenses and redistribution rights separately.

## Maintenance and permissions

[AGENTS.md](AGENTS.md) is the authoritative work order. General write access is not authorization to change it or source repositories. Obtain scoped approval for the relevant files and branch. Keep commits focused, verify the actual baseline and check the changed documents after writing.
