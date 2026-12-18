# Resolve the request

## Identify the work

- Use `BRIEF` for the goal, `SOURCE` for the product being edited and `DESTINATION` for the target. A style reference can influence the requested traits without becoming the original or the destination.
- Infer `MODE` from intent. New starts from an idea. Restyle improves supplied views. Both combines them. In Both, assign each requested view to one mode unless the user explicitly assigns modes by direction. Only add new siblings when the user wants to extend the flow.
- Follow `PLATFORM` or inherit the product's platform. For an unspecified new product, use a coherent cross-platform mobile design and choose one phone for preview.
- Use `REFERENCES` for visual inspiration. Respect `RESEARCH` limits such as supplied-only or offline. A search for public examples never authorizes uploading a private source.
- Apply `RESTYLE_RANGE` using the [source audit](restyle.md#set-the-permitted-distance). Follow `ARTWORK` restrictions, including reuse-only requests. Connect confirmed actions by default unless `PROTOTYPE` requests static screens.

## Resolve an existing target first

For follow-ups, find the named directions, screens and states before inferring new counts. A targeted revision adds no primary frames. Use the current design as the working baseline and the protected original as the fidelity reference. Preserve unaffected components, directions and screen order. A request for fresh alternatives from an existing original still uses the counts below.

“Revise screen 3 of direction 2” changes only that view. “Another version of direction 2” creates one new direction with the same screen list unless narrowed. For a blend, retain the chosen base and transfer only the named traits.

## Count new deliverables

1. `ITERATIONS` is the number of complete alternatives. Use the requested positive integer. Otherwise, a complete list of directions sets the count, an explicit single result means one, and the default is three. For a fresh request with partial directions, use the larger of three and the highest numbered slot. “Make #4 denser” implies four. Numbered steps in a flow do not count as directions.
2. `SCREENS` is the number of primary phone views in each direction. Accept an ordered list directly or in `SCREEN_LIST`. If only a number is given, choose that many useful views. If neither is given, use the distinct original views, a single focused screen or a short journey for a new app, usually three screens. Several crops of one view count once.
3. A named confirmation, sheet or focused field counts when the user lists it as a screen. Otherwise keyboard layouts, overlays, component states, repairs and references are supporting work. Represent a named sheet as the full phone at that moment.
4. Flag inconsistent counts, out-of-range directions and lists that disagree with the requested total. Never round, pad or silently truncate. Batch large requests without changing the total.

## Plan the iteration matrix

Before creating designs, list one row for each iteration and one column for each ordered screen. Fill every intersection with a planned primary frame. Total primary frames = `ITERATIONS × SCREENS`, including in Both mode. Use numbered rows until names are settled. Even an identical entry view needs its own top-level frame in each row.

| Iteration | 1 · Browse | 2 · Detail | 3 · Confirm |
| --- | --- | --- | --- |
| 1 | 1.1 | 1.2 | 1.3 |
| 2 | 2.1 | 2.2 | 2.3 |
| 3 | 3.1 | 3.2 | 3.3 |

These coordinates identify planned cells, never Figma node IDs. Keep the same ordered screen names and purposes across rows. A row owns its visual system, entry point and routes. A column shows alternatives for the same moment. Building only 1.1, 2.2 and 3.3 leaves six screens missing.

Track the matrix outside the design canvas. As work progresses, record each cell's direction, screen, mode, source ID if applicable, saved frame ID, intended action and review status. Keep helper states separate. For another version of a selected direction, plan just the additional row. For targeted edits, track only the affected existing frames.

## Apply instructions and revisions

Apply `PRESERVE` and `AVOID` as hard boundaries. Start with the shared `DIRECTION`. Layer `ITERATION_DIRECTIONS` onto their numbered rows and screen-specific requests onto their named views. A more specific preference overrides only the detail it names. Choose the remaining directions from the product evidence.
