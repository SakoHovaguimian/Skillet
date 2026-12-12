---
name: implement-spec
description: "Review an existing feature plan against current repository evidence and produce a self-contained implementation specification with readiness gates. Use when asked to check a plan's implementation readiness, add architecture and scope guardrails, or prepare an execution handoff after planning. Do not use for the initial product-planning interview, feature implementation, or review of an implemented diff."
disable-model-invocation: true
---

# Implement Spec

## Outcome

Review readiness and deliver one self-contained implementation specification.
Preserve settled intent and concrete feature details. Add current evidence,
local conventions, decision boundaries, and execution gates. Leave implementation
to a later user instruction.

## Inputs and preconditions

Inherit supplied answers. Discover repository facts before asking for missing
decisions.

- **Plan.** Accept any source. Obtain the plan, identity/version, decision record,
  and actual approval evidence. Ask for a missing plan. Mark undocumented approval
  unknown regardless of wording.
- **Scope.** Identify selected platforms (any combination of BE/API, Web, iOS),
  exact editable repositories, reference-only projects, non-goals, and deferrals.
  Ask only about unresolved scope or targets. Confirm ambiguous candidates
  before treating them as editable.
- **Review.** Delegate only with express review authorization. Record requested
  model/reasoning settings and existing operational permissions. Permission for
  future implementation workers never authorizes review workers.
- **Implementation.** Inherit an explicit orchestration choice from the plan or
  user. If unknown, ask whether to use multi-agent orchestration. Continue
  independent discovery while waiting, but settle this before the final package.
  If yes, prepare worker handoffs per the specification contract. If no, retain
  one implementation owner and omit the delegation section.

Resolve bundled links from this installed `SKILL.md` directory. Load each
required reference at its workflow step.

## Workflow

1. Extract outcomes, workflows, acceptance criteria, settled choices, relevant
   rejected alternatives, deferred dependencies, and authorization. Distinguish
   approvals from proposals. Classify each delta as clarification, evidence
   correction, or material change. Show and obtain a decision before adopting
   changes to scope, behavior, contracts, architecture, ownership, dependencies,
   or permissions. Reopen settled choices only on material new evidence. Never
   request blanket reapproval of an unchanged approved plan.
2. Reuse current discovery. Verify revisions and consequential local changes.
   Inspect applicable `AGENTS.md` files, routed engineering/style/business guides,
   tooling configuration, nearest usable same-layer examples, direct callers, and
   actual registration. Find maintained guides when entry points are missing
   or boilerplate.
   Read selected sections of [Platform readiness](references/platform-readiness.md)
   and trace each workflow and relevant security boundary. Record paths and symbols.
3. Read the [specification contract](references/spec-contract.md). Build its Pattern
   Lock and per-target style/tooling profiles. Verify named artifacts or mark
   them proposed. Map consequential choices to rows. Check example fit against
   actual responsibilities and current rules regardless of shared template ancestry.
4. Resolve gaps without restarting product discovery. For missing patterns or
   material contradictions, show affected rows, searched areas, nearest candidates,
   and why they fail. Recommend the smallest resolution with files,
   responsibilities, interfaces, and a short sketch when helpful.
   - A new business entity can follow a known pattern. Require pattern approval
     for new ownership, layering, data flow, lifecycle, registration, caching,
     persistence, or component composition. Outcome approval alone is insufficient.
     For each approved new pattern, schedule one representative implementation
     and an update to the existing maintained guide before wider reuse.
   - If a client needs missing backend capability, ask whether to include BE
     work, defer the behavior, or accept explicitly labeled mock-only scope.
   - Ask at most three targeted questions per batch, each with a recommendation
     and tradeoff. Pause dependent work, finish only independent read-only
     discovery, then yield for answers. Silence grants no approval.
5. Form complete dependency-ordered slices under the contract's sequencing,
   delegation, verification, and authorization rules. Preserve sound ordering and
   concrete contracts. Explain material reordering. Mark every slice dependent
   on a deferral BLOCKED and retain independent ready work. When orchestration
   is approved, assign by ownership and dependencies without a fixed worker cap.
   Require each worker to receive its complete context package before editing.
   Schedule concurrency within verified runtime limits.
6. Assign READY, PARTIAL, or BLOCKED per contract. Report approval and execution
   authority separately. Resolve material questions before unconditional handoff.
   Deliberate deferral permits at most a bounded PARTIAL package. Missing overall
   approval alone does not lower technical readiness.
7. Assemble the canonical package, then apply the Composition prose pass. Preserve
   concrete models, routes, limits, mutation semantics, file changes, recovery,
   and observable acceptance criteria alongside guardrails. Stop after delivery.

## Constraints

- Keep review read-only. Never edit application code or instructions, add
  dependencies, start servers, run builds/tests/migrations, create branches or
  worktrees, commit, push, or deploy. Deliver in chat. Create no audits, scratch
  exports, source/history copies, or specification files unless requested.
- Follow user requirements and approved exceptions for intent, target instructions
  for conventions, code for behavior and wiring, and scoped designs for appearance
  and interaction. Use the canonical backend for current API, identity,
  authorization, validation, and errors. Surface material conflicts and show
  current and approved intended contracts.
- Keep templates and siblings reference-only. Never impose template rules on a
  descendant. Preserve local differences and repository boundaries even for
  upstream dependencies. Carry permanent contract guardrails into execution
  and leave review-only restrictions here.
- Scale review and output to the feature. Never invent frameworks, flags, fallback
  layers, migrations, background machinery, or documentation to fill the format.
  Never weaken checks, expose secrets or private payloads, fabricate evidence, or
  claim unperformed verification.

## Composition

Consume prior planning without rerunning it. Never invoke implementation during review.

<interface>
| Invokes | When | Carries in | Expects back | If unavailable |
| --- | --- | --- | --- | --- |
| `$unslop` | Final review, if this workflow owns it | Complete artifact, decisions, evidence anchors, readiness labels, authorization boundaries | Clearer prose, same technical meaning and structure | Deliver unchanged and note the skipped pass |
</interface>

Invoke `$unslop` once on the complete user-facing artifact after its technical
content is final, unless a parent workflow owns the final artifact, in which
case the outermost workflow makes the single pass. `$unslop` may improve prose
but must not change technical meaning: preserve code, paths, symbols, commands,
measurements, quoted decisions, evidence anchors, classification labels, and
document structure. If `$unslop` is unavailable, deliver the artifact unchanged
and note the skipped pass.

Preserve readiness, approval evidence, blocked dependencies, and every execution
guardrail through that pass.

## Failure handling

- Missing plan, target, or required reference. Name the gap, block affected work,
  and request the minimum source or decision. Never invent substitutes.
- Missing bundled file. Report the resolved installed path and request a complete
  reinstall. Never silently use the source checkout or skip readiness requirements.
- Unclear command behavior or permission. Inspect its definition and classify it
  for later verification without running it.
- Unverified implementation worker settings. Record execution prerequisites.
  For known unavailable settings, report the limitation and require acceptance
  of an alternative before delegation. Never silently substitute or claim
  unconfigured settings.
- Changed revisions or contracts. Reopen only materially affected rows and
  decisions. Preserve user changes, never reset, and skip unrelated re-review.

## Output contract

Start with brief readiness, ready/blocked scope, approval evidence/status,
first eligible slice, and classified material deltas. Follow with one self-contained
Implement Spec following the specification contract, executable
without this conversation or installed skills. Delimit it with `Begin Implement Spec`
and `End Implement Spec`. For BLOCKED, give concrete blockers and decisions and omit
the executable start instruction. Stop for required answers. Never claim compilation,
runtime correctness, visual parity, production readiness, or security certification
from read-only review.
