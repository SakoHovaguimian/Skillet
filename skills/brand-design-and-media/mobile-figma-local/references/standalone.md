# Standalone Desktop workflow

Use this fallback when the full mobile design workflow is unavailable. For a theme-only request, resolve the requested roles, apply them through [Desktop](desktop.md#author-the-theme) and verify the resulting definitions and any requested bindings. Skip screen creation.

## Resolve the roles

Check the active project's `RNTheme.swift`, `RNTheme+*Key.swift`, theme initializer, `RNDefaults.swift`, `GRLayout.swift` and `GRSpacing.swift` if available. Map theme `id` and `isLightMode` to the requested appearances. Use the app's resolved values over the defaults below. Keep protected existing visuals and report differences from the code. For a new concept without source, label project-specific values as proposals.

Use slash paths in a local collection such as `App theme`. Create only the roles and dependencies in scope. Use `COLOR` for solid colors with alpha, `FLOAT` for numbers and `STRING` for font family and style. Keep gradients and materials editable. Match these paths to the target app before writing iOS code syntax.

| Variable path | Frontend keys or values |
| --- | --- |
| `RNTheme/foreground/<key>` | `ForegroundKey` primary, secondary, tertiary, quaternary, disabled |
| `RNTheme/background/<key>` | `BackgroundKey` primary, secondary, tertiary, quaternary, quinary, border |
| `RNTheme/textColor/<key>` | `TextColorKey` title, titleInverted, body, bodyInverted, button, placeholder |
| `RNTheme/palette/<key>` | `PaletteKey` success, warning, error, info, link, highlight, premium, destructive, online, offline, skeleton |
| `RNTheme/spacing/<key>` | `SpacingKey` none 0, extraSmall 4, small 8, small2 12, medium 16, medium2 20, large 24, large2 32, extraLarge 48, extraLarge2 64 |
| `RNTheme/radius/<key>` | `RadiusKey` none 0, extraSmall 4, small 8, small2 12, medium 16, medium2 18, large 24, extraLarge 32 |
| `RNTheme/fonts/<KEY>/<field>` | `FontKey` BILLBOARD_1–5, HEADER_1–5, TITLE_1–7, SUBTITLE_1–5, BODY_1–5, NOTE_1–5. Bind fontFamily, fontStyle or fontWeight, and fontSize. Separate Figma line height and tracking from theme font attributes. |
| `RNTheme/shadow/<role>/<field>` | `ShadowKey` card, subtle, offset, neon, hard, inner. Keep color with alpha, radius, x and y. Preserve the supplied neon color. Verify how the renderer draws inner. |
| `RNTheme/buttonBounceStyle/<field>` | `ButtonInteractionStyle` scale, opacity, brightness, asButtonHaptic. Document haptics in the interaction notes. |
| `RNTheme/alertStyle/<field>` | `AlertThemeStyle` maxWidth, cardCornerRadius, edgeHorizontalPadding, titleContentToButtonVerticalSpacing, buttonInteritemSpacing, buttonCornerRadius. Keep optional and adaptive behavior. |

Use a text style such as `RNFont/BODY_3` for `RNTheme.FontKey.BODY_3` and an effect style such as `RNShadow/subtle` for `RNTheme.ShadowKey.subtle`. Record both the style and resolved properties. Keep concentric corner behavior distinct from a fixed radius.

Bind these semantic aliases to `RNTheme/spacing/<key>` by purpose. A shared value does not merge roles.

| Auto Layout use | Alias → key |
| --- | --- |
| Page sides, card interior, space below navigation | `GRLayout/pageInset`, `GRLayout/cardInset`, `GRLayout/navigationToContent` → `medium` independently |
| Touching rows, supporting detail, adjacent controls | `GRSpacing/none` → `none`, `GRSpacing/tight` → `extraSmall`, `GRSpacing/related` → `small` |
| Within a group, between groups, major separation | `GRSpacing/group` → `small2`, `GRSpacing/section` → `medium`, `GRSpacing/large` → `large` |

For a missing structural or relationship role, add a meaningful lowerCamelCase GR alias to an existing spacing key where possible. Report the proposed frontend name, target, reason and uses. Preserve an unmatched measurement as a scoped custom value. For example, `GRSpacing/group` maps to `GRSpacing.group` → `RNTheme.SpacingKey.small2` (12 pt by default).

## Deliver screen work

1. Preserve the source's task, data, state, routes and protected traits. For a focused edit keep the existing IDs. For alternatives plan a complete screen list per direction, normally three directions unless the brief specifies otherwise. Use the original views or choose a short useful journey when the list is open. Resolve conflicting counts before writing.
2. Give each direction a distinct product decision and visual approach. Keep content comparable. Build one row per direction with a separate editable portrait phone frame in every column. Use native platform chrome, safe areas, Auto Layout, live text, instances and real content. Keep overlays, artwork and keyboard states out of the primary count unless requested.
3. Capture the first affected screen before extending each row. Use an authorized independent reviewer when available, otherwise label self-review. Score hierarchy and craft at 20 points each, usability, brand, platform fit and accessibility at 15 each. Rate each 0–4 and multiply its weight by the rating divided by four. Require 85/100, complete evidence and no blocking issue. Allow two repair rounds per direction with a fresh capture. If blocked, retain the result, identify the gap and continue other directions.
4. Complete every approved row. For interactive work, wire each row to its own entry, transitions, retained state and exits. Verify the distinct frame IDs, visual consistency, bindings, text growth, contrast, touch bounds, keyboard and scroll reach. Compare restyles with the original. Confirm every requested route by readback and play it when possible. Report each as Played, Inspected, Unverified, Unwired or Failed with evidence. Count played routes separately.
