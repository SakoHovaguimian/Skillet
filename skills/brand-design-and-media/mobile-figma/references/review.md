# Review the rendered design

## Before extending a direction

1. Capture the first affected Figma frame with real content, chrome and intended artwork. Inspect at phone size and full resolution. For a restyle, compare the unchanged source at matching scale. For a targeted edit, show the actual changed state, including any error or keyboard involved. A layer tree is insufficient.
2. Inspect touch bounds, measure contrast and apply the relevant [text and content probes](resilience.md) to this view. Obtain the [screenshot critique](#obtain-a-fresh-critique) and [score the result](#score-the-result). Correct the highest-impact issues in the responsible frame or component. Capture the changed view again and reassess it against the same criteria.
3. If a new direction starts with a shared or generic view such as sign-in, its approval covers only that view. Once it passes, repeat the same review and scoring on the first requested screen where the direction's decision is visible. Never add a screen for this purpose.
4. Allow at most **two rounds of repairs per direction** across these early checks. The initial review and verification of the last repair do not consume repairs. Stop early on a pass. If a required screenshot cannot be inspected or a direction still falls short, keep the work already built, identify the exact shortfall and continue independent directions. Do not propagate an unapproved design.

## Obtain a fresh critique

Use a separate read-only reviewer with image access when available and authorized. Give them the rendered view, intended task, platform, fixed requirements, relevant source and necessary measurements. Withhold the designer's rationale, intended rating and earlier scores. Never share private material outside the authorized environment. The reviewer returns observations and scores. The author owns edits and verification.

If a separate reviewer cannot see the image safely, perform the same critique yourself and label it **Self-review**. Never infer reviewer independence from a second pass by the author. If feedback conflicts with a locked requirement, honor the requirement and resolve the underlying problem another way.

Ask the reviewer to describe what reads first and what they would tap before explaining any proposed fix. Where does the eye go next? Can one thumb reach the action with the keyboard visible? What looks unfinished or like a default? With the logo hidden, would it pass as a shipped screen and remain recognizable? Apply the [comparison with shipped work](art-direction.md#challenge-the-rendered-result) where evidence exists.

Require an observed region or control and its effect on the task for every deduction. Keep a brief private record of the frame ID, reviewer type, evidence, score, fix and verified result. A screenshot can suggest reachability. Use actual bounds, contrast measurements and interaction evidence for claims that require them.

## Score the result

Rate each criterion from 0 to 4. Use 0 for an observed failure, 1 for severe friction, 2 for an issue that materially slows the task, 3 for a usable result with a specific minor weakness and 4 for a convincing result supported by evidence. Missing evidence is **unverified**, never a guessed score.

| Criterion | Weight | What earns full credit |
| --- | ---: | --- |
| Hierarchy and comprehension | 20 | The intended fact, decision and next action are apparent in reading order. |
| Visual craftsmanship | 20 | Type, edges, grouping, depth and materials remain deliberate at phone size. |
| Product usability | 20 | The visible choices, prerequisites, feedback and way out suit the task. Critical details are easy to compare. |
| Brand distinctiveness | 15 | A useful product detail survives the logo-cover check. For a standard entry screen, reward system fidelity and restraint. A restyle remains faithful to its original. |
| Mobile authenticity | 15 | The preset, chrome, reach, touch bounds, safe areas and input layout fit the actual phone. |
| Accessibility | 10 | Contrast is measured, cues survive color loss and text growth preserves the primary task. |

Add each weight multiplied by its rating divided by four. Do not round up. A pass requires **at least 85/100** and no blocker. A lower score or a blocker requires another repair while budget remains. If a criterion lacks evidence, obtain it before passing. When it remains unavailable, withhold a total and mark the review incomplete. Do not increase a rating without fresh evidence.

A hidden or unreachable required action, misleading consequence, lost required content, inaccessible essential cue or violated source constraint blocks approval regardless of the total. Score the rendered view separately from later proof of working navigation.

## Final review

Inspect all requested views in the saved file, including the last screen in each direction. For a targeted revision, limit the review to changed states and their dependents. Inspect adjacent views for regressions without restyling them.

- Reconcile actual frame IDs, names, order, count and phone sizes with the brief. Inspect live text, Auto Layout, instances, image crops, shadow clipping, pinned bars and the last scrollable item. Confirm that the originals remain intact.
- Apply [content stress checks](resilience.md) and [system comparisons](system.md#compare-the-built-frames). Compare [all pairs](directions.md#compare-the-directions) at the decision screen. Check [source fidelity](restyle.md#reject-drift) on every restyled view.
- Inspect keyboard states, submit, errors and dismissal. Complete the [route verification](flows.md#verify-the-saved-prototype) for interactive work. Flag any blocker anywhere in the journey, even if the first view scored well.
- Correct local defects in the narrowest appropriate layer. Verify changed views and affected links again. If a repair changes a scored view, replace its stale score. A score applies only to the view and state inspected.
