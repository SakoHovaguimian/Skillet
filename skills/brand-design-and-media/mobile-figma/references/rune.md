# Rune variables and frontend handoff

## Resolve the theme before drawing

1. Identify the target app, theme and required appearances. When available, read the project's resolved Rune dependency (`RNTheme.swift`, `RNTheme+*Key.swift`, `RNStyleProtocol.swift`), active theme initializer and its referenced definitions. Match Figma modes to the theme's `id` and `isLightMode`. Check `GRLayout.swift` and `GRSpacing.swift` in the app. Use `RNDefaults.swift` only for defaults the theme actually inherits. Keep application files read-only.
2. For a new product without code, use the names and scales below. Choose colors, type and effects for the brief. Identify which values are design proposals and which come from a verified theme. Preserve the target platform's units and conventions.
3. For existing work, inspect library and local collections, modes, styles, aliases, bindings and affected instances. Reuse by identity, purpose, type and resolved values in all requested modes. Preserve compatible library names and map them to Rune in the handoff. For an explicitly requested rename, check consumers and keep the editable variable or style ID. Protect unrelated consumers and shared definitions.
4. If the design and code disagree, retain the protected design, show both values and flag the difference. A familiar name or equal number alone cannot establish equivalence. Scope new definitions to the destination when a shared definition would change other views. When a library offers only primitives, create local role aliases pointing to those primitives.

## Make and bind the roles

Use a local collection such as `App theme` for new work. The slash paths below are the actual Figma names. Keep case and underscores. Create only requested roles, roles the design uses and their dependencies. Reuse them on subsequent runs. Follow the integration's [native binding steps](figma.md#save-native-bindings).

1. Create missing typed variables, then aliases and composite styles. Fill each required mode, including alias targets. Keep names stable across themes. Set modes on the intended frames so descendants inherit them. Isolate incompatible directions in separate collections or styles when modes cannot express them.
2. Bind the actual fill, stroke, text range, effect, Auto Layout property or corner. Apply the named style to its consumers. Keep platform kit instances and component-owned defaults intact. Do not add a second inset where a component already supplies it.
3. Put the exact frontend key in new descriptions and, for verified variable mappings, iOS code syntax when supported. Examples include `RNTheme.TextColorKey.body` and `GRLayout.pageInset`. Preserve existing metadata. Keep proposed identifiers out of code syntax.

### Colors and surfaces

Use `COLOR` variables for solid colors, including alpha. Append one key to each path. Preserve separate roles even when they share a swatch.

| Figma path | Rune key type | Keys |
| --- | --- | --- |
| `RNTheme/foreground/` | `RNTheme.ForegroundKey` | `primary`, `secondary`, `tertiary`, `quaternary`, `disabled` |
| `RNTheme/background/` | `RNTheme.BackgroundKey` | `primary`, `secondary`, `tertiary`, `quaternary`, `quinary`, `border` |
| `RNTheme/textColor/` | `RNTheme.TextColorKey` | `title`, `titleInverted`, `body`, `bodyInverted`, `button`, `placeholder` |
| `RNTheme/palette/` | `RNTheme.PaletteKey` | `success`, `warning`, `error`, `info`, `link`, `highlight`, `premium`, `destructive`, `online`, `offline`, `skeleton` |

For a gradient or material from `RNColorSource`, preserve its paint or effect style, stops, opacity and treatment. Bind supported parts and note any approximation. A single sampled color loses this information.

### Layout, spacing and corners

Create separate `FLOAT` variables for `RNTheme/spacing/<key>` and `RNTheme/radius/<key>`. These are Rune's default point values. A theme can override either scale independently.

| Key | none | extraSmall | small | small2 | medium | medium2 | large | large2 | extraLarge | extraLarge2 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `RNTheme.SpacingKey` | 0 | 4 | 8 | 12 | 16 | 20 | 24 | 32 | 48 | 64 |
| `RNTheme.RadiusKey` | 0 | 4 | 8 | 12 | 16 | 18 | 24 | — | 32 | — |

Create each used GR role as a Figma variable alias to its `RNTheme/spacing/` target. Bind the alias at the use site. The three structural roles and the section gap can change independently even though all four default to 16 pt.

| Figma alias | Frontend role | Spacing target | Bind to |
| --- | --- | --- | --- |
| `GRLayout/pageInset` | `GRLayout.pageInset` | `medium` | Horizontal page padding |
| `GRLayout/cardInset` | `GRLayout.cardInset` | `medium` | Card padding |
| `GRLayout/navigationToContent` | `GRLayout.navigationToContent` | `medium` | Space below navigation |
| `GRSpacing/none` | `GRSpacing.none` | `none` | Touching rows |
| `GRSpacing/tight` | `GRSpacing.tight` | `extraSmall` | Heading and supporting detail |
| `GRSpacing/related` | `GRSpacing.related` | `small` | Icon and label, adjacent controls |
| `GRSpacing/group` | `GRSpacing.group` | `small2` | Items within a group |
| `GRSpacing/section` | `GRSpacing.section` | `medium` | Independent groups or entries |
| `GRSpacing/large` | `GRSpacing.large` | `large` | Major sections |

When a distinct purpose needs a new role, define a descriptive lowerCamelCase alias in the owning group. For example, a new `GRLayout/sheetInset` could target `RNTheme/spacing/medium2`. Mark `GRLayout.sheetInset` as proposed with its key, uses and reason until it exists in the app. For an unmatched value preserve the measurement and specify the correct family's `.custom(...)` where available. Keep one-offs local. Never invent an existing Rune case or start a second numbered scale.

For fixed theme corners use `RNTheme/radius/<key>`. For `RNCornerRadius.concentric`, record the container, minimum key and uniformity. Treat measured corners as a preview of that rule. Border widths, image sizes, hit targets and shadow blur have their own meanings.

### Typography

Create and apply a text style named `RNFont/<KEY>` for each used `RNTheme.FontKey`. Choose by purpose, then check the active `RNTheme.Fonts` face, weight and size. The numeric suffix is part of the key. The examples below follow `RNTheme.Fonts.default` in ascending key order. This preset uses the rounded system face except for the serif `HEADER_1`.

| Valid keys | Typical use | Default sizes (pt) | Default weights |
| --- | --- | --- | --- |
| `BILLBOARD_1` through `BILLBOARD_5` | Display figures or statements | 48, 56, 64, 72, 80 | Heavy |
| `HEADER_1` through `HEADER_5` | Screen and section headings | 16, 20, 22, 28, 36 | Heavy |
| `TITLE_1` through `TITLE_7` | Item and control titles | 12, 12, 14, 16, 18, 22, 24 | Medium, bold, bold, bold, semibold, semibold, heavy |
| `SUBTITLE_1` through `SUBTITLE_5` | Supporting headings | 12, 14, 16, 18, 20 | Medium |
| `BODY_1` through `BODY_5` | Reading text | 12, 14, 16, 18, 20 | Regular |
| `NOTE_1` through `NOTE_5` | Captions and metadata | 10, 10, 12, 14, 16 | Regular for the first, ultraLight for the rest |

Load the resolved face. Under `RNTheme/fonts/<KEY>/`, bind `fontFamily` (string), `fontStyle` (string) or `fontWeight` (number), and `fontSize` (number) to the text style. Bind explicit `lineHeight` and `letterSpacing` where applicable. These suffixes describe Figma fields. Distinguish extra typesetting decisions from the theme's UIFont. Apply text color independently, including mixed ranges. Check the rendered face and wrapping after substitution. For an unmatched font, preserve the exact face and size and identify the `.custom(UIFont)` requirement.

For example, `RNFont/TITLE_4` maps to `RNTheme.FontKey.TITLE_4` and `.runeFont(with: .TITLE_4)`. Use `RNFont` as a Figma style group. Only cite a Swift type or wrapper named `RNFont` if the project defines one.

### Shadows and effects

Use `RNShadow` as the Figma effect style group. Create and apply a style for each used shadow. For example, `RNShadow/card` maps to `RNTheme.ShadowKey.card` and `.runeShadow(.card)`. These values describe `RNTheme.Shadow.default` before any Figma blur adjustment.

| Role | Color | Radius | x | y |
| --- | --- | ---: | ---: | ---: |
| `card` | Black 10% | 8 | 0 | 4 |
| `subtle` | Black 5% | 4 | 0 | 2 |
| `offset` | Black 20% | 10 | 10 | 10 |
| `neon` | Blue 70% in storage, overridden by the caller | 20 | 0 | 0 |
| `hard` | Black 25% | 0 | 0 | 2 |
| `inner` | Black 30% | 4 | 0 | 2 |

Under `RNTheme/shadow/<role>/`, bind `color` (color with alpha) and `radius`, `x`, `y` (numbers) to the corresponding effect fields. Record any blur conversion, spread, extra layers or blend differences. Rune's standard modifier uses the same outer shadow renderer for `inner`. Check the project's renderer before choosing a Figma inner shadow. For `.neon(color:)`, retain the supplied color per use. For `.none`, remove the effect. For `.custom(color:radius:x:y:)`, report all four inputs.

### Pressed controls and alerts

For applicable controls, map `RNTheme/buttonBounceStyle/` to `RNTheme.ButtonInteractionStyle` fields `scale`, `opacity`, `brightness` and `asButtonHaptic`. Preserve the pressed variant and record behavioral details such as haptics that the prototype cannot express.

For alerts use `RNTheme/alertStyle/` with `maxWidth`, `cardCornerRadius`, `edgeHorizontalPadding`, `titleContentToButtonVerticalSpacing`, `buttonInteritemSpacing` and `buttonCornerRadius`. Follow the active `RNTheme.AlertThemeStyle` references to spacing and corner roles. Preserve an unset width and layout-dependent corners as rules.

## Verify and hand off

Read back saved variables and style IDs, alias chains, consumer bindings and resolved values in each requested mode. Inspect text ranges, effect fields, insets, gaps and corners after overrides. Recheck changed screens visually and confirm nearby modes, instances and originals stayed intact. A rendered match alone cannot verify a binding. For definitions alone, verify the saved definitions without inventing consumers.

Return a compact **Frontend handoff**. Name the theme or fallback and modes. Group repeated uses by role. Include the Figma path or existing library name, exact frontend key or proposed addition, resolved value per mode, affected use and status (created, reused, renamed, bound, unbound or unverified as applicable). Include alias targets and distinguish verified bindings from definitions alone. Flag substitutions and mismatches with both values.

| Figma | Frontend | Example using Rune defaults | Use and status |
| --- | --- | --- | --- |
| `GRSpacing/group` | `GRSpacing.group` → `RNTheme.SpacingKey.small2` | 12 pt | Card item gap, alias bound |
| `RNFont/BODY_3` | `RNTheme.FontKey.BODY_3` | Rounded system, regular, 16 pt | Description, text style applied |
| `RNShadow/card` | `RNTheme.ShadowKey.card` | Black 10%, radius 8, x 0, y 4 | Card, effect style applied |
