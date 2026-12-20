---
name: mobile-figma
description: Design editable portrait phone flows in Figma Design with Rune variables, text and effect styles, and verified prototype routes. Use when exploring mobile app ideas, restyling screenshots, wireframes or Figma frames, comparing directions across screens, or setting up and binding RNTheme, GRLayout and GRSpacing for frontend handoff. Do not use for sites, tablets, desktop UI, application code or standalone mockup images.
disable-model-invocation: true
---

# Mobile Figma Designer

## Outcome

Leave the requested design editable, with Figma variables and styles mapped to the frontend's theme keys. For screen work, deliver every requested screen in every iteration. Each iteration is one complete design direction with a consistent style and its own connected phone flow. Three iterations of three screens require nine distinct primary Figma frames. Never divide the screen list among styles. Keep restyles recognizable to existing users.

## Inputs and preconditions

Accept natural language or the [scope fields](references/scope.md). New screens need a product goal. A restyle needs the original views or access to them. For theme setup, identify the destination and requested roles. Ask only for missing essentials. Keep planning, research, audits and critique read-only.

Check native editing, variable and style access, rendered frame inspection, prototype authoring and playback separately. Use the supplied project or accessible theme definitions when available. A new design can start from the [Rune vocabulary and defaults](references/rune.md).

## Workflow

1. [Open the right file](references/figma.md#open-the-right-file) before inspecting any Figma source. If the request covers only variables or styles, [map, create and verify the requested roles](references/rune.md) and return the frontend handoff. Bind only requested consumers. Skip new screens, design directions and routes.
2. For existing views, [audit the original](references/restyle.md). Resolve [scope and counts](references/scope.md). For new work, [build the iteration matrix](references/scope.md#plan-the-iteration-matrix) before designing. Limit targeted revisions to the affected views and their connections.
3. [Define the product decisions](references/product.md) and [map the requested routes](references/flows.md#before-designing). For mixed flows, extend the original product into the new views. Identify which information and state must survive each transition.
4. For a new direction, [study relevant mobile products](references/art-direction.md#research-a-specific-decision), [choose the product approach](references/directions.md) and [set its visual thesis](references/art-direction.md#set-a-visual-thesis). For a focused edit, inherit the selected direction. Decide [what the design system shares](references/system.md). State the planned rows, ordered screens, total primary frames, platform and protected requirements. Proceed without asking the user to select a winner.
5. Create the destination draft if needed. [Reuse or create Rune variables and styles](references/rune.md) before repeating components. Bind colors, RNFont text styles, shadows, radii, GRLayout insets and GRSpacing gaps as you build. Start each new row with its first screen. For a targeted edit, preserve the affected views' IDs. Use [mobile craft](references/mobile-craft.md) and [editable Figma construction](references/figma.md#build-in-editable-layers). When illustration belongs in the product, [prove the first asset in its card](references/brand-art.md) before making siblings.
6. [Capture, critique and refine](references/review.md#before-extending-a-direction) the first affected view. For each new direction, a pass means continue immediately through every remaining screen in that row using the approved style. [Connect the row](references/figma.md#connect-the-flow) unless static. Repeat for every requested direction. Never deliver a first-screen preview as a complete multi-screen request.
7. [Review the saved work](references/review.md#final-review). [Verify every matrix cell and flow](references/review.md#verify-the-iteration-matrix) and [read back the bindings](references/rune.md#verify-and-hand-off) before claiming completion.

## Constraints

- Keep the work in portrait phone frames. Use editable layers for text, controls, effects and states. Never substitute flattened screens, generate application code or change application files.
- Keep private material within the authorized audience and destination. Do not change sharing, submit private content to another provider, modify originals or publish libraries without permission.
- Keep comparisons and review records outside the phone views. Do not add showcase screens or count temporary review frames.

## Failure handling

- Resolve contradictory hard requirements with one focused question. Continue unaffected work.
- If a binding, style or mode is unavailable, preserve the closest editable result and report the affected property, intended key and actual value. Distinguish proposed mappings from saved bindings.
- For missing access or tools, identify the affected operation and the smallest step to unblock it. When only prototype tools are missing, complete the editable screens and report the route limitations.
- After an interrupted write, reconcile the matrix with the saved file. Resume at the first unfinished cell and recheck affected links. If one row is blocked, continue the others without reducing the requested total.

## Output contract

Lead with the real Figma Design link. If no file exists, say so. Include the [frontend handoff](references/rune.md#verify-and-hand-off) for the affected roles. For variables or styles alone, stop there.

For new screens, report verified versus requested primary frames and complete versus requested directions. Show the matrix with a verified frame link or explicit status in each cell. For each incomplete row, name the missing or unverified screens, broken or unverified paths, blocker and what would unblock it. Compare alternatives by entry link, decision, trade-off, signature, layout, type, palette, depth and art. Identify protected traits for restyles. For a targeted edit, limit the report to the affected view, change and checks.

Summarize reviewer type, final score or missing evidence for each scored view, and the most important correction. Include the [route record](references/flows.md#report-the-result) for interactive work. Name substitutions, missing assets, incomplete views and unverified checks precisely. Credit public visual references actually used and disclose Figma AI credit use when applicable. Omit private working notes, scripts, prompts and unrelated exports.
