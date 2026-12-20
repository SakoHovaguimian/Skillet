# Local Figma Desktop operations

## Connect and inspect

1. Check `figma_get_status` and `figma_list_open_files`. If needed, open the intended file in Desktop and run Plugins → Development → Figma Desktop Bridge. If missing, import the bridge manifest supplied by the local Figma Console installation. Keep the plugin running.
2. Match the connected document to the user's source or destination. For new work create a blank Design draft in the requested workspace through Desktop if possible, otherwise request a connected draft. Use `figma_navigate` with the verified URL and lock when available. It only switches between connected files. Confirm the file, page and target IDs after switching or reconnecting.
3. Inspect the selection, nearby space and existing components with the bridge. Use `figma_get_variables` and `figma_get_text_styles` where available. Use `figma_execute` with the native Plugin API for full mode values, variable aliases, text and effect styles, component bindings and prototype reactions. Check source and destination separately. Resolve library references by key in the destination before binding.
4. Compare the design with the active app theme and its Rune and GR definitions when accessible. Reuse matching IDs by semantic role, type and mode. Preserve compatible library names and record their frontend equivalents. Rename in place only within the requested scope. Isolate conflicting values from protected consumers.

## Author the theme

Use the design workflow's role map or the [standalone vocabulary](standalone.md#resolve-the-roles). Batch related changes in the connected document. Return created and reused IDs after each batch.

1. In `figma_execute`, find the existing local collection and variables before creating missing ones with `figma.variables`. Set each required mode with `setValueForMode`. For GR roles, pass a `createVariableAlias` result targeting the appropriate `RNTheme/spacing/` variable. Keep each direction's mode on its own frames. When supported, set iOS code syntax on new variables with verified symbols, such as `setVariableCodeSyntax("iOS", "GRSpacing.group")`.
2. Bind layout padding and gaps to their GR aliases, corner fields to `RNTheme/radius/` and solid fills and strokes to the matching color variables. `figma_bind_tokens` can apply existing tokens and styles. Use the Plugin API for missing definitions, per-field bindings and paint edits. Assign the paint returned by `setBoundVariableForPaint` back into the correct fill or stroke list.
3. Load the actual font face before editing text. Apply a text style such as `RNFont/TITLE_4`. Bind the style's family and face or weight, size and any specified line height and tracking with `setBoundVariable` where supported. Preserve mixed text ranges. Apply `RNTheme/textColor/title` separately.
4. Apply an effect style such as `RNShadow/card`. Use `setBoundVariableForEffect` for supported fields. Map the role's color, radius, x and y to `color`, `radius`, `offsetX` and `offsetY`. Assign the returned effects to the style, retain their order and check the rendered blur. Preserve gradients, materials and interaction details that require additional native properties.
5. Describe each new style with its exact theme key. Treat RNFont and RNShadow as Figma groups. Keep proposed roles clearly labeled and use the app's actual symbols for code syntax.

## Read back the result

- Reopen the saved definitions by ID. Compare their names, types, mode values and alias targets. Resolve the variable for each affected consumer in its inherited or explicit mode. Check the actual bound properties, including paint, style and text range bindings. Read back the applied text and effect style IDs. Distinguish an unused definition from a bound property.
- Capture modified views with `figma_capture_screenshot`. Inspect font substitution, line breaks, spacing, clipping, shadows and changes outside the requested scope. Check interactions by reading saved reactions. Use Desktop presentation mode for available playback.
- If a batch returns no evidence or disconnects, inspect what persisted before resuming. Never create a second collection or duplicate style just because a response was lost. Report unresolved bindings by layer and property.
