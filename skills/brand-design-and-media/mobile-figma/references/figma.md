# Figma Design authoring

## Open the right file

Honor any caller-imposed connection restrictions throughout the workflow. With a verified local Desktop Bridge connection, follow the caller's file selection and recovery steps and keep all Figma operations on that bridge. Use the session steps below only for integrations that support them.

1. Work from the request, supplied links and available tool descriptions first. Identify the original, any inspiration and the intended destination. Check support for native edits, rendered screenshots, library instances, file creation, prototype interactions and playback separately. Follow the host integration's access, session, billing and recovery requirements.
2. As soon as a Figma file key is known, start the session if supported. This precedes even a read-only source lookup, screenshot, metadata request or library inspection. Reuse the session identifier on eligible calls. When only a selection is available, resolve the key with the host's selection or session mechanism before reading the design. If a required session fails, pause file operations.
3. If editing an existing file, reserve clear space next to the original for alternatives. For a new file, choose the team or workspace the user named. When there is only one eligible destination, use its drafts. If several are plausible, ask which should own the draft. A read-only original can supply evidence for a separate authorized destination.
4. Defer creating a file until scope is settled. Use a single Figma Design draft for all directions unless instructed otherwise. If creation provides the first file key, start the session immediately after creation. For multiple files follow the connector's session scope. When creation is unavailable, request an editable destination.
5. Inspect each relevant file. Find the target page, available space, styles, variables, fonts, assets, components, libraries and existing connections. Examine interactions for the affected controls before modifying them. Reuse verified matches. If a required library cannot be accessed, flag the gap. In a blank draft without that requirement, use local components, variables and styles.

## Save native bindings

- Use the integration's variable and style tools or its authorized Plugin API. For new definitions, set values in each applicable mode. Use real variable aliases for GR roles. For code syntax use the verified iOS symbol, for example `setVariableCodeSyntax("iOS", "GRLayout.pageInset")`.
- Bind Auto Layout padding, item spacing and corner fields directly. With the Plugin API, assign the returned paints and effects from `setBoundVariableForPaint` and `setBoundVariableForEffect` back to the correct list. Map shadow x and y to `offsetX` and `offsetY`. Use `setBoundVariable` on text styles for supported typography fields.
- Save the IDs of created and reused definitions. After a partial write inspect the destination before retrying. [Verify bindings on the saved consumers](rune.md#verify-and-hand-off).

## Build in editable layers

- Place new phone frames at page level on one page. Lay out each flow left to right, with one row per direction and aligned columns for corresponding screens. Name each frame by direction, order and purpose, such as “02 · By availability / 03 · Review booking”. Keep direction labels outside the viewport.
- Match each primary frame to its [matrix position](scope.md#plan-the-iteration-matrix). Keep component masters, overlays and supporting states outside the primary grid. Shared components may appear as instances inside multiple frames.
- Load the real typefaces. Build [shared roles and component variants](system.md#build-with-a-clear-owner-for-each-decision) and [save native bindings](#save-native-bindings) before repeating controls. Put pressed, selected, disabled, loading and saved feedback on the control that changed.
- Use fixed phone viewports with real scroll overflow. Use Auto Layout for groups, padding, growing text and stable tap areas. Constrain line width and let labels grow vertically. Reserve absolute positioning for intentional overlays. Clip media or scrolling areas without clipping raised edges. Keep individual content assets replaceable.
- Adapt emphasis, density and scroll behavior to each step. A shared system can support different card layouts.

## Connect the flow

1. Use the [requested routes](flows.md#before-designing) to map each visible control to its trigger, ordered actions and destination or local state. Wire the supported paths with native prototype interactions and the [motion guidance](mobile-craft.md#motion). Give each direction its own entry frame and name the flow start when supported. Use that row’s frame IDs for navigation, including branches and return paths.
2. Navigate between top-level frames on the same page. Use a variant for local feedback and a dismissible overlay for a temporary surface. Supply a working exit from each temporary state. Use history only when it reliably reaches the intended previous view.
3. Remap copied interactions, overlay targets and instance overrides to their own direction. Preserve selection, scroll and unfinished work across related steps. A fresh run must not inherit another row's state.
4. Leave unknown or out-of-scope routes unwired in the alternatives. Preserve source connections. Do not imply that a prototype stores data, sends a message or makes a real purchase.
