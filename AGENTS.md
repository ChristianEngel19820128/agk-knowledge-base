# AGK Knowledge Base — Agent Instructions

Repository: `ChristianEngel19820128/agk-knowledge-base` · AppGameKit Studio / Tier 1.
Maintain a public, project-independent technical reference for developers and automated agents. The owner decides scope, priorities, and publication. Reusable implementation guidance and reproducible evidence take precedence over article volume.

**Protected work order:** Changes to AGENTS.md require an explicit organizational instruction. General write access, research requests and implementation approvals are insufficient. Present proposed rule changes in the conversation first.

## 1. Entry and scope

1. Read AGENTS.md and [README.md](README.md); check the actual target branch HEAD. For maintenance, inspect the current [TODO.md](TODO.md) and affected documents. Do not rely on stale handoffs or assumed chat/file transfer.
2. Before generating, changing or reviewing AGK code, read [AGK-CORE.md](AGK-CORE.md) in full and the affected technical references. For KB research, read the relevant existing entries before proposing changes. Check IDs and duplicates.
3. Read articles, experiments and pinned source files only as needed. Consult historical Git versions only for a concrete historical or evidence question. Do not require the entire KB as routine implementation context.
4. Identify the question, expected/observed behavior, applicable AGK version/platform, source revision and existing approval. Distinguish built-in AGK behavior from custom game code.

**Read-only by default.** Requests to investigate, review or collect ideas do not authorize a commit. Agree on concrete files, content and branch before writing. An existing approval remains valid for necessary steps within its agreed scope; a genuine expansion requires a separate proposal and approval. A candidate or TODO entry is not an implementation instruction.

- Work on `main` only with approval for this repository.
- Do not modify SonecBot, Crystals or any other source repository as part of a KB change. Cross-repository work requires its own explicit instruction.
- Do not change LICENSE, rewrite Git history, release or perform unrelated operations without explicit approval.
- Keep commits focused and describe actual changes. Check existing files and real HEAD before writing; do not silently overwrite concurrent changes.

External agents use the reading instructions in README and AGK-CORE; this work order governs maintenance of the Knowledge Base, not the external project's permissions or game design.

## 2. Evidence and technical findings

Every finding needs a concrete source, scope, limitations and per-claim evidence status:

- **Locally tested:** developer actually compiled or ran the relevant test; distinguish compile, visual, functional and measured results.
- **Code-reviewed:** verified against inspected, pinned source; not a runtime guarantee.
- **Hypothesis:** plausible but unproven explanation.
- **Design decision / proposal:** intended behavior, not a confirmed implementation or engine rule.
- **Evidence missing:** insufficient evidence for a claim. Use for backlog triage or explicitly identified open observations in references; never present it as verified guidance.

Record AGK version, platform, renderer, hardware, tested revision and conditions when relevant; state **not recorded** or **not tested** rather than guessing. Prefer pinned commits and line links; inspect exact source before quoting or making technical claims. Separate AGK APIs from custom input, timers, drawing, sprite management, collision and physics. Do not infer universal engine defects from one project or system; use an isolated reproduction for engine-level claims where practical.

Prefer newer applicable, better-supported findings over superseded recommendations. A recent hypothesis does not override older verified evidence; different conditions may justify different recommendations. Surface contradictions and limitations, rather than silently changing the meaning of older tests.

## 3. Document ownership and current knowledge

| Location | Leading responsibility |
| --- | --- |
| AGENTS.md | Protected, stable permissions and work rules; aim for roughly 8,000 characters, with justified exceptions for safeguards. |
| README.md | Public entry point, reading rules and stable navigation. |
| AGK-CORE.md | Compact preventive reference for frequent AGK language/compiler and implementation pitfalls; aim for roughly 6,000 characters, never omit essential safeguards just to meet a target. |
| references/ | Selectively loaded technical guidance, stable IDs, short examples, evidence and applicability limits. |
| references/source-projects.md | Pinned source and license provenance; recent applicable sources first. |
| topics/ | Explanatory articles when extra context is useful. |
| experiments/ | Reproducible tests, historical measurements, conditions and interpretation limits. |
| TODO.md | Open investigations, deferred candidates, missing evidence and next active focus. No completed-work chronology or duplicate reference inventory. |
| CONTRIBUTING.md | Submission, evidence and reference formatting procedure. |

**Document size exceptions:** AGENTS.md intentionally exceeds its 8,000-character guideline to retain the approved permission, evidence and acceptance safeguards. AGK-CORE.md slightly exceeds its 6,000-character guideline to retain preventive guidance and stable source links. These exceptions do not change the compactness targets.

One finding has one leading location for full guidance. Short preventive summaries in the core and concise cross-links are useful; avoid duplicate detailed rules. Keep reference IDs stable when correcting or expanding evidence. A compact reference entry is a complete contribution; no new article is required.

Replace outdated current guidance rather than accumulating dated development notes. Preserve older tested results in pinned experiments/source records and Git. Do not create full archive copies or reactivate finished/deferred work solely from historical entries. Keep documents compact without artificial compression; count characters, not lines, and explain necessary exceptions.

Work status and evidence status are independent. Retain Backlog, Research, Draft, Review, Published and Deferred where relevant. Published means available, not universally proven. A published reference may identify an open observation if the uncertainty and missing evidence are explicit. Do not mark an unfinished investigation resolved merely because its observation has been documented.

## 4. Intake, research and approved changes

1. Check baseline, existing references, source provenance and duplicates.
2. Identify the narrow transferable finding and distinguish project choices from engine behavior. Present competing explanations and evidence gaps where relevant.
3. Propose the leading destination, smallest useful change, scope and required verification. Obtain scoped approval.
4. Implement coherent work packages independently within that scope; avoid unrelated rewrites or new research. Keep English as the main KB language, use short original or attributed examples and verify licensing.
5. Check changed Markdown, links, IDs, evidence labels, actual source references and document ownership. Update affected documents at the same work-package boundary; do not routinely edit every file.
6. Close with the actual commit/revision, what was verified, unresolved limitations and one next active focus. Update TODO when open work changes; remove completed tasks once their result is at the leading location. Preserve evidence in the reference or pinned sources, not in a growing handoff log.

Capture reusable findings from source projects with revision, test evidence, safe alternatives and open questions. An external report is a candidate, not authorization to edit the KB or source project. No independent new investigation or runtime test is required merely to retain a clearly labeled observation. Use [CONTRIBUTING.md](CONTRIBUTING.md) for entry format.

## 5. Tests, regressions and acceptance

- Distinguish assistant source review, translated numerical/simulation checks and actual AGK compile/runtime tests. Never claim execution, screenshots, hardware tests, browser sessions or hosted releases not actually performed.
- The developer performs local AGK builds and target-platform tests. Windows, local HTML5/Apache and hosted embeds are separate evidence environments. A summary test confirmation counts as such; missing individual logs are neither invented passes nor presumed failures.
- Accepted evidence remains valid for its tested revision and conditions. Repeat only for a relevant regression, changed dependency/version/platform, applicability gap, or a stronger claim that requires evidence. HEAD changes alone are not a reason to repeat tests.
- A newly discovered regression reopens the relevant test gate: identify the specific behavior and actual path, obtain approval for a focused correction and rerun affected checks. Preserve the failed result as historical evidence.
- Select test scope according to risk. Optional, unavailable or deliberately deferred tests are not automatic blockers; distinguish those from required acceptance criteria. Report known test counts, conditions and limitations.
- For performance, compare fair baselines and equivalent workloads, separate resource build/update/draw/emission, do not double-count nested timers, and distinguish average cost, frame tails, CPU/GPU timing and functional acceptance. See [testing methodology](topics/testing-methodology.md) and [performance](references/performance.md).
- Code HEAD, tested revision and exported build may differ. Leave missing export SHAs open.

## 6. Public scope and sources

Initial sources: SonecBot (`develop`) and Crystal Columns / Crystals (`main`). See [source-projects.md](references/source-projects.md). They are evidence sources, not dependencies. Further projects require verification of access, licensing, actual source revisions and evidence.

Do not copy private handoffs, secret tokens, private project/user information, unreviewed speculative snippets or material without redistribution rights into public documentation. Preserve original project licenses and attribution; verify source licensing before substantial reuse. No cross-project release, deployment or game-design decisions are part of KB maintenance.
