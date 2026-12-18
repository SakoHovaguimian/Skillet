# Mobile visual craft

Use the product's established system first. For a new design, start with these choices and adjust to the task. Work in logical phone units.

## Device and chrome

- Match an existing phone's native viewport. Otherwise use the requested Figma phone preset. Fallbacks are 393 × 852 or 402 × 874 pt for iOS and 412 × 917 dp for Android. Match the prototype device, kit dimensions and safe areas. Keep comparable directions at the same size. Never stretch kit bars to fit a different aspect ratio.
- Use instances from the current official Apple or Android and Material design kits for the target OS. Include the applicable status bar, navigation or app bar, tab or bottom navigation bar, home indicator or gesture bar, and keyboard. Match appearance, locale and navigation mode. Avoid duplicating system regions already drawn by the presenter.
- Let backgrounds extend to the edges. Inset controls and critical text around cutouts and system gestures. Leave enough scroll inset for the last item to clear persistent controls. Keep frequent actions within thumb reach and separate from destination tabs.
- When the matching kit part is unavailable, prefer an approved equivalent from the product library. Otherwise use an editable, dimensionally matched substitute if permitted. Record the source and affected screen for every substitution. Never describe a substitute as an official instance.

## Type and spacing

- Give the main decision one strong signal through position, scale or contrast. Use one or two type families. Start with a 32/38 title, 20/26 section heading and 14/20 supporting label. Use tabular figures for changing numbers. Wrap long labels and allow rows to grow.
- For iOS start with 17/22 pt body text and at least 44 × 44 pt hit areas. For Android start with 16/24 sp body text and 48 × 48 dp targets. Expand the hit area around small symbols without overlapping neighbors.
- Start with 16–20 side margins and 16 inside cards. Try 4 between tightly related lines, 8 from label to control, 12–16 between siblings and 24–32 between sections. Align baselines and optical edges. Use a single column for scanning, or two columns with a 12-unit gap when comparing visual items.
- Group ordinary rows through alignment and spacing. Reserve cards for distinct objects. For concentric corners subtract the inset from the outer radius. A 24-unit corner around an image inset by 8 takes a 16-unit inner radius.

## Icons

Choose one icon family from the product library, the platform kit or an approved collection. For a new product, look first for SF Symbols on iOS or Material Symbols on Android. Match stroke weight, optical size and baseline. Use that family's filled or selected variants consistently. Never draw replacement paths by hand, use emoji as controls or mix sets to fill gaps. If a glyph is unavailable, use a clear text label where allowed or flag the gap. Preserve supplied brand marks.

## Color and contrast

1. Derive the primary hue from the product's existing brand or a specific association in the brief. Explain internally what the hue communicates. Choose a supporting hue and, when useful, a restrained complementary accent. Keep status colors distinct from branding.
2. Build a tonal ramp for each hue. Vary perceptual lightness from near dark to near light, reducing chroma near the extremes. Derive a quieter neutral ramp for surfaces. Preserve the source's light or dark appearance in a restyle unless authorized to change it.
3. Assign actual sRGB values to named roles for canvas, grouped and raised surfaces, borders, primary and supporting text, action and its label, selection, focus and feedback. Pair meaning with a label, icon or shape. Bind the resolved values to the design. Reuse the roles for illustration and effects.
4. Use gradients only where they explain light or focus. Pick related tones from the ramp, set their direction and inspect the midpoint. Keep busy transitions away from copy.
5. Compute contrast for the rendered foreground and background in each state, using a contrast tool or the formula below. Composite translucent layers first. Check the worst background under text, icons and focus cues across gradients, images and scrolling surfaces. Aim for at least 4.5:1 for ordinary text and 3:1 for qualifying large text and essential non-text controls or state cues. Change the tone, backing or opacity and recalculate if a pair fails. Do not round up or mark an unmeasured pair as verified.

For manual calculation, normalize each sRGB channel to 0–1. For a channel c at or below 0.04045, use c / 12.92. Otherwise use ((c + 0.055) / 1.055) raised to 2.4. Relative luminance is 0.2126R + 0.7152G + 0.0722B using those linear values. Divide the lighter luminance plus 0.05 by the darker luminance plus 0.05.

## Depth and materials

Use a dark neutral from the current palette for shadows. Start with zero horizontal offset and spread. Let the surface's behavior determine its elevation.

| Surface | Starting treatment |
| --- | --- |
| Canvas and ordinary rows | Keep one plane. Add a divider only when spacing leaves grouping ambiguous. |
| Lifted feature | Pair a contact shadow at 8% opacity, Y +1, blur 3 with an ambient shadow at 7%, Y +6, blur 16. On press, try ambient Y +2 and blur 6 while keeping the hit area stable. |
| Floating action tray | Separate scrolling content with a raised tone and a shadow at 12%, Y −4, blur 18. |
| Modal sheet | Try a 24-unit top radius, a shadow at 16%, Y −8, blur 28 and a 28% scrim when the background is blocked. |

On dark surfaces use a lighter raised tone or a subtle rim. Avoid piling shadows onto every row. Check the direction of light against the artwork.

On iOS versions that use Liquid Glass, use the kit's regular material for floating navigation and controls over scrolling content. Reserve clear glass for media with dependable contrast. Keep cards and reading surfaces on standard materials. Avoid glass on glass and extra shadows over kit effects. Inspect the control over both light and dark content and use a more opaque treatment for reduced transparency.

## Input and keyboard

For every screen with an editable field, build a keyboard-up layout alongside the resting state. Use a focused variant or supporting frame. Show the caret, retained value, appropriate input type and return key. Cover each distinct keyboard or field position that changes the available space. Scroll the focused field and any error into view. Keep the action reachable above the keyboard, account for its inset once and preserve input when dismissed.

Connect focus, submit and dismissal where prototyping is enabled. Simulate text entry with named states when necessary. For static work show the layout without wiring. Label actions with the outcome, such as “Book for $48” or “Save address”. Preserve exact source copy when locked.

## Motion

Use the product's established transitions when specified. Otherwise use these prototype defaults.

- Push a detail view in from the trailing edge over 300 ms with ease-in-out. Reverse the direction on back and mirror the edges for right-to-left layouts.
- Move sheets up from the bottom over 300–350 ms with ease-out. Dismiss downward over 250 ms with ease-in. Keep the parent visible beneath the scrim.
- Switch peer tabs instantly and retain each tab's position. Keep local state feedback on the control. For reduced motion use an instant change or a short dissolve instead of travel.
