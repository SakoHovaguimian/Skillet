---
name: mobile-figma-local
description: Design editable portrait phone flows and bind Rune variables, text styles and effects in Figma Desktop through the local Desktop Bridge. Use when creating or restyling mobile screens, comparing connected directions or mapping RNTheme, GRLayout and GRSpacing in a new or existing file with figma-console-local. Do not use for cloud Figma access, sites, tablets, desktop UI, application code or standalone mockup images.
disable-model-invocation: true
---

# LOCAL Figma Mobile Designer

## Outcome

Deliver the requested editable phone designs or variable and style changes in the verified Desktop document. Make the frontend keys and their resolved values inspectable. Own the local connection, final saved-file checks and handoff.

## Inputs and preconditions

Identify the product goal or requested roles, source views, destination and protected details. Resolve ambiguous documents before writing. Planning, critique and audits are read-only. A request to set up variables alone needs no screens or prototype.

Live Figma work requires the `figma-console-local` MCP server and the Desktop Bridge plugin running in each relevant document. Check native editing, variable and style access, capture, prototype editing and playback separately.

## Workflow

1. [Connect the intended Desktop file](references/desktop.md#connect-and-inspect). For a new draft, settle scope before creation. Preserve originals and identify the controls, bindings and routes affected by existing-file edits.
2. Use `$mobile-figma` for the design and Rune mapping workflow under the local restrictions below. Keep a single run and one set of edits. Use the [standalone workflow](references/standalone.md) for any missing design or theme guidance.
3. During that workflow, [create and bind the roles through the bridge](references/desktop.md#author-the-theme) before repeating components. Use RNTheme variables, RNFont text styles, RNShadow effect styles, independent corner radii, GRLayout structural aliases and GRSpacing gap aliases. Extend the app roles when a purpose is missing. For a setup-only request, limit writes to requested definitions and consumers.
4. [Verify the saved result](references/desktop.md#read-back-the-result) before reporting. Release any lock you acquired, including after an interrupted run.

## Constraints

- Use only `figma-console-local` for Figma operations, including delegated work. Keep the same verified Desktop connection. Do not start a cloud session or fall back to another Figma server, REST or a personal access token.
- Keep screens, text, effects and controls editable. Preserve unrelated layers, shared library assets and prototype routes. Do not publish libraries, change sharing, send private material elsewhere or change application files.

## Composition

| Invokes | When | Carries in | Expects back | If unavailable |
| --- | --- | --- | --- | --- |
| `$mobile-figma` | Once for the requested design or theme work | Brief, scope, verified Desktop targets, local-only operations, accessible theme sources, protected roles and verification limits | Design or token changes through the bridge, frontend mappings, affected IDs, visual review and route evidence as applicable | Disclose the missing workflow and use the standalone guide with the same bridge and scope. |

## Failure handling

- If disconnected, restore the bridge and verify the file and target IDs again. Reconcile partial writes before retrying. If blocked, name the exact missing Desktop step and finish any independent work.
- If a property cannot be bound, preserve the editable appearance and identify the unbound property and intended role. Report missing fonts, unavailable modes, inaccessible libraries and unverified playback separately.

## Output contract

Lead with a verified Figma link when available. Otherwise give the verified file, page, frame or collection names and IDs available through the bridge. Never invent a URL.

Include a **Frontend handoff** for affected variables and styles with Figma names, frontend keys, aliases, resolved values by mode, uses and verification status. Separate new proposals and remaining gaps. For definitions alone, omit screen reporting.

For screen work, include verified coverage by direction and screen, the distinguishing design decisions, protected traits, visual review evidence, corrections, route results and remaining blockers. Limit targeted edits to affected views and checks. Credit any public references used.
