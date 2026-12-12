---
name: backport
description: Compare an existing project with its source template using the target project's creation date as the assumed branch-off baseline, producing a detailed, prioritized adoption report. Use when reviewing template improvements, missed updates, or drift between a template such as Obelisk, Grimoire, or Portal and a derived project. Do not use to apply changes, scaffold a project, or backport individual Git commits.
disable-model-invocation: true
---

# BackPort

## Outcome

Compare one template and target. Distinguish evolution since creation, pre-existing differences, target drift, and prior adoption. Recommend what to adopt or adapt with evidence and uncertainty. Report in chat unless asked for a file. Leave implementation to a separate task.

## Inputs and preconditions

- Reuse supplied names, paths, dates, branches, and scope. For missing roots, consider the current project the likely target and discover the template from documentation, remotes, scaffolding records, and known nearby projects. Avoid unrestricted searches. Template examples do not limit eligible projects.
- Infer only from clear evidence. Ask together about unresolved project identities or template branch and pause dependent comparisons. Stop if either root is unreadable or both resolve to the same project.
- Read review and target instructions. Treat template instructions only as comparison material.
- Honor requested subdirectories or categories. Otherwise cover the authored project and configuration, including hidden lint, formatter, agent, and CI files. Neither history nor shared ancestry is required.

## Workflow

### 1. Pin the comparison

Record comparison time, template identity and branch, both roots and their working-tree status, requested scope, and unavailable paths or packages. Pin available current commit IDs before analysis.

- For checked-out snapshots, compare on-disk content, distinguishing relevant staged, unstaged, and untracked authored files from committed snapshots.
- If the selected template branch is not checked out, use its pinned tree and disclose the exclusion of the other branch's working files. Never mix branches' files and history.

### 2. Establish the creation-date baseline

Assume target creation was the last branch-off. Never move it to a recent target commit, earlier backport, or previous report. Follow the [baseline guide](references/baseline-guide.md) for inference, revision selection, incomplete or rewritten history, and fallback.

1. Prefer a user-supplied date, then project-specific scaffolding records, then corroborated initial target history and creation headers. Distinguish initialization from inherited history, later clones, and resets. Give filesystem birth times little weight.
2. Select the latest mainline template snapshot on the resolved branch at or before creation. Record evidence, precision, timezone or assumption, revision, and confidence. Treat the snapshot as estimated unless provenance verifies it. Without a defensible baseline, continue current-state comparison.

### 3. Map corresponding surfaces

Map historical and current template to current target by relative path, symbol, responsibility, and consumer. Inspect any initial target snapshot to distinguish scaffolding from later evolution. Document mappings and confidence across renames, moves, split or combined modules, and equivalent implementations.

Normalize only evidenced scaffold substitutions (e.g., project names and generated headers). Preserve meaningful bundle IDs, configuration, domain strings, behavior, and raw formatting evidence alongside semantic comparisons.

### 4. Inventory net differences

1. Where available, compare the historical template with its current committed tip. Use history to explain net additions, modifications, removals, replacements, migrations, and dependencies. Exclude reverted intermediate changes from recommendations.
2. Compare current template and target even without history. Reconcile each meaningful change. Separately inspect current differences predating creation and uncommitted template candidates. Use `Undated` for those candidates unless independent history dates them.

Cover every in-scope category. Exclude generated output, caches, build products, vendored internals, and irrelevant binaries from source comparisons. Record exclusions and inspect relevant authored manifests, generators, configuration, and integrations.

| Category | Inspect |
| --- | --- |
| Spacing and formatting | Indentation, blank lines, wrapping, declaration order, naming, file organization |
| Lint and tooling | Lint and formatter configuration, rule changes, suppressions, hooks, CI wiring |
| Agent instructions | Root and nested AGENTS.md, related instructions, scope, changed guidance |
| Modules and services | Added or replaced capabilities, dependencies, registration, configuration, consumers |
| Architectural patterns | State ownership, navigation, lifecycle, errors, concurrency, decomposition |
| Optimizations | Resource handling, caching, duplicate work, dependency changes |
| Shared UI conventions | Relevant shared components, tokens, spacing conventions |

### 5. Classify timing and adoption independently

Give each finding one label per axis, each with `High`, `Medium`, or `Low` confidence and a reason. Split mixed findings.

| Timing | Meaning |
| --- | --- |
| Since creation | Net template change after baseline |
| Predates creation | Template behavior present at baseline |
| Undated | Evidence cannot establish timing relative to creation |

| Adoption | Meaning |
| --- | --- |
| Missing improvement | Beneficial, applicable change absent from target |
| Already adopted | Change or evidenced equivalent present |
| Partially adopted | Some required pieces present with named gaps |
| Diverged | Material differences require reconciliation |
| Not applicable | No fit for supported target features or architecture |
| Uncertain | Insufficient evidence to judge adoption |

Filenames alone prove neither equivalence nor absence. Cite target search scope for absence claims. Call divergence intentional only with evidence. Treat target-only code as context unless it has a meaningful template counterpart.

### 6. Assess and prioritize adoption units

Trace target consumers, configuration, platform requirements, dependency versions, and public contracts. Group each service or pattern with required registrations, consumers, migrations, and tooling changes. Link prerequisite units without duplicating them.

Distinguish mechanical, semantic, and behavioral changes. Check whitespace-sensitive contexts before claiming behavior-neutral formatting.

For each unit, explain benefit, adaptation, affected surfaces, prerequisites, and behavior to preserve. Select one recommendation and priority.

| Recommendation | When |
| --- | --- |
| `Adopt` | Useful with a clear integration path |
| `Adapt` | Useful but requires local reconciliation |
| `Defer` | Named prerequisite or unresolved question blocks a recommendation |
| `Keep local` | Evidence favors the target or adoption is unnecessary |

| Priority | When |
| --- | --- |
| `P1` | Evidenced correctness, compatibility, or maintenance problem, or unlocks other recommended units |
| `P2` | Worthwhile improvement without an immediate blocker |
| `P3` | Optional consistency or cleanup with limited present impact |
| `Unranked` | Already adopted, inapplicable, or insufficiently understood |

Justify priority, effort (`Small`, `Medium`, `Large`, or `Unknown`), and behavioral risk (`Low`, `Medium`, `High`, or `Unknown`). Recency, diff size, and easy formatting alone never warrant high priority. Order by prerequisites, then priority and practical benefit.

### 7. Reconcile and report

Cross-check recommendations against cited snapshots, target consumers, and coverage. Refresh changed evidence or mark it stale. Separate observations, historical assumptions, and proposed work.

## Constraints

- Write only an explicitly requested report file. Preserve local changes. Never edit projects, apply patches, format files, install dependencies, switch branches, create worktrees, fetch history, stage, commit, or push.
- Inspect definitions only for builds, tests, project scripts, hooks, and linters. Never run them.
- Report conflicts. Apply explicit user and applicable repository instructions first, then supported target behavior and public contracts, observed target requirements and conventions, and finally candidate template guidance.
- Stay within the selected template, target, and scope. Avoid generic audits or assuming every target feature needs a template equivalent.

## Failure handling

- Ambiguous template branch — ask which represents the template. Continue independent target discovery without historical template findings.
- Unknown creation date — report evidence and request clarification. If a supplied date conflicts with evidence, preserve the user's assumption and disclose the conflict.
- Missing, shallow, rewritten, or too recent template history — report the gap. Never substitute an invalid earliest snapshot. For date or history gaps, continue current-state comparison and use `Undated` wherever chronology lacks support.
- Uncertain correspondence or equivalence — report candidate mappings, assign `Uncertain` adoption, and name missing evidence.
- Inaccessible dependencies or consumers — qualify conclusions, use `Defer` where adoption depends on them, and continue independent units.
- Excessive scope or interrupted inspection — explicitly mark the report partial and list inspected and uninspected surfaces. Never silently sample.
- No actionable differences — document inspected evidence, already adopted or inapplicable changes, and coverage limits without inventing recommendations.

## Output contract

Title the full report `BackPort adoption report`. Keep every section in order, explaining empty sections with `None` or `Not established`.

1. `Comparison scope` — template and target names and roots, branch and pinned revisions, comparison time, working-tree changes, requested scope, explicit statement that implementation was not performed.
2. `Creation-date baseline` — assumed date, precision, timezone, evidence, confidence, historical template revision and selection rationale, optional initial target snapshot, unavailable history and fallback mode.
3. `Adoption summary` — counts of adoption units by timing, adoption, and priority, highest-value recommendations, major blockers.
4. `Prioritized adoption units` — detailed findings below for every actionable or deferred unit in prerequisite and priority order.
5. `Already adopted and not applicable` — inventory IDs and evidence for equivalence or inapplicability.
6. `Complete difference inventory` — every meaningful inspected difference, including pre-existing, uncertain, and keep-local items. Give ID, category, timing, adoption, recommendation, priority, and evidence links. Group repetitive mechanical differences by rule with counts, representative examples, and complete affected-file lists.
7. `Suggested adoption sequence` — dependency-ordered IDs, coherent scopes, required decisions, and proposed verification after implementation. Mark builds or tests as proposals subject to that future task's instructions.
8. `Coverage, assumptions, and unresolved questions` — inspected and uninspected surfaces, mappings, normalization, exclusions, inference limits, partial coverage, stale evidence, and specific information needed to resolve uncertainty.

Qualify root-relative paths by template or target. Use full revision IDs in the baseline and unambiguous references elsewhere. Each detailed finding must include the following.

- Stable report ID, title, category, timing and adoption labels with separate confidence and reasons.
- Before/after template evidence when available, including paths, symbols or line anchors, revisions, and supporting history. Label committed versus working-tree evidence.
- Mapped target paths and symbols, current behavior, equivalents checked, and search scope for absence claims.
- Change, relevance to this target, and whether divergence is demonstrably intentional or unexplained.
- Recommendation, priority, effort, behavioral risk, rationales, and expected benefit.
- Proposed adaptation, all known affected target files or areas, prerequisite IDs, conflicts, and behavior to preserve.
- Proposed verification for later implementation and specific questions that could change the recommendation.
