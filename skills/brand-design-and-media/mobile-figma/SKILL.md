---
name: mobile-figma
description: Design editable portrait phone screens in Figma Design and check the requested prototype routes. Use when exploring mobile app ideas, restyling screenshots, wireframes or Figma frames, or comparing interaction and visual directions with independent iteration and screen counts. Do not use for sites, tablets, desktop UI, application code or standalone mockup images.
disable-model-invocation: true
---

# Mobile Figma Designer

## Outcome

Deliver every requested screen in every iteration. Each iteration is one complete design direction with a consistent style and its own connected phone flow. Three iterations of three screens require nine distinct primary Figma frames. Never divide the screen list among styles. Keep restyles recognizable to existing users.

## Inputs and preconditions

Accept natural language or the [scope fields](references/scope.md). A new product needs a goal. A restyle needs the original views or access to them. Ask only for missing essentials. Planning, research and critique alone do not authorize a design run.

Live work requires native editing and inspection of rendered frames. Check prototype authoring and playback separately. A reviewer or reference search may be unavailable. Use the fallbacks in the relevant guides.

## Workflow

1. [Open the right file](references/figma.md#open-the-right-file) before inspecting any Figma source. For existing views, [audit the original](references/restyle.md). Resolve [scope and counts](references/scope.md). For new work, [build the iteration matrix](references/scope.md#plan-the-iteration-matrix) before designing. Limit targeted revisions to the affected views and their connections.
2. [Define the product decisions](references/product.md) and [map the requested routes](references/flows.md#before-designing). For mixed flows, extend the original product into the new views. Identify which information and state must survive each transition.
3. For a new direction, [study relevant mobile products](references/art-direction.md#research-a-specific-decision), [choose the product approach](references/directions.md) and [set its visual thesis](references/art-direction.md#set-a-visual-thesis). For a focused edit, inherit the selected direction. Decide [what the design system shares](references/system.md). State the planned rows, ordered screens, total primary frames, platform and protected requirements. Proceed without asking the user to select a winner.
4. Create the destination draft if needed. For new work, build one complete row at a time. Start with its first screen. For a targeted edit, work only on the requested existing views and preserve their IDs. Use [mobile craft](references/mobile-craft.md) and [editable Figma construction](references/figma.md#build-in-editable-layers). When illustration belongs in the product, [prove the first asset in its card](references/brand-art.md) before making siblings.
5. [Capture, critique and refine](references/review.md#before-extending-a-direction) the first affected view. For each new direction, a pass means continue immediately through every remaining screen in that row using the approved style. [Connect the row](references/figma.md#connect-the-flow) unless static. Repeat for every requested direction. Never deliver a first-screen preview as a complete multi-screen request.
6. [Review the saved work](references/review.md#final-review). [Verify every matrix cell and flow](references/review.md#verify-the-iteration-matrix) before claiming completion.

## Constraints

- Keep the work in portrait phone frames. Use editable layers for text, controls, effects and states. Never substitute flattened screens, generate application code or change application files.
- Keep private material within the authorized audience and destination. Do not change sharing, submit private content to another provider, modify originals or publish libraries without permission.
- Keep comparisons and review records outside the phone views. Do not add showcase screens or count temporary review frames.

## Failure handling

- Resolve contradictory hard requirements with one focused question. Continue unaffected work.
- For missing access or tools, identify the affected operation and the smallest step to unblock it. When only prototype tools are missing, complete the editable screens and report the route limitations.
- After an interrupted write, reconcile the matrix with the saved file. Resume at the first unfinished cell and recheck affected links. If one row is blocked, continue the others without reducing the requested total.

## Output contract

Lead with the real Figma Design link. If no file exists, say so. For new work, report verified versus requested primary frames and complete versus requested directions. Show the matrix with a verified frame link or explicit status in each cell. For each incomplete row, name the missing or unverified screens, broken or unverified paths, blocker and what would unblock it. Compare alternatives by entry link, decision, trade-off, signature, layout, type, palette, depth and art. Identify protected traits for restyles. For a targeted edit, link the affected view and report only the change and its checks.

Summarize reviewer type, final score or missing evidence for each scored view, and the most important correction. Include the [route record](references/flows.md#report-the-result) for interactive work. Name substitutions, missing assets, incomplete views and unverified checks precisely. Credit public visual references actually used and disclose Figma AI credit use when applicable. Omit private working notes, scripts, prompts and unrelated exports.
