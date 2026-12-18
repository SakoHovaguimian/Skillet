# Mobile Figma Designer examples

Use `$mobile-figma` in Codex or `/mobile-figma` in Claude Code. Connect a Figma integration with permission to edit Design files and capture frames. Connected flows also need prototype editing. A live walkthrough requires access to presentation mode.

An iteration is a complete design direction. The screen count applies to each direction. Supporting states, including a keyboard shown over a form, stay outside the primary count unless you name them as screens.

## Three iterations with three screens each

> Use $mobile-figma to design a class booking app. Create 3 iterations with 3 screens each. Connect Browse, Class details and Confirmation. Let the directions start with availability, instructor and class type respectively.

Expect **nine editable phone frames and three separate flows**. Read across a row to follow one flow. Read down a column to compare the same screen in different directions.

| Direction | Browse | Class details | Confirmation |
| --- | --- | --- | --- |
| A · Availability | Browse A | Class details A | Confirmation A |
| B · Instructor | Browse B | Class details B | Confirmation B |
| C · Class type | Browse C | Class details C | Confirmation C |

Each row carries its own style through all three screens. Selecting a class in Browse B opens Class details B and continues to Confirmation B. The first screenshot review happens during construction. You do not need to choose a winner for the other screens to be built.

If Confirmation B is missing, the report should show 8 of 9 frames, identify the gap in B and explain what blocked it. If the frame exists but its link is broken, the report should show 9 of 9 frames and an incomplete flow in B.

## What to expect

The skill reviews a screenshot before extending each direction. An independent reviewer is preferred when available and permitted. Otherwise the review is labeled as a self-review. The score describes that screen only. A score below 85/100 or a blocking issue triggers a repair, with up to two repair rounds per direction. If a direction stalls, the report identifies the affected view and the reason.

You can set the research boundary in plain language. “Use only my supplied references” keeps the design work grounded in your material. “Compare how two shipped apps handle the same decision” invites visual research using public, generic terms. You can also specify “reuse existing artwork only” or “keep this static.”

## Explore three ways to start a workout

> Use $mobile-figma to design an iOS strength training app. Create 3 iterations with 4 screens each. Connect Choose a session, Session details, Active workout and Summary. Make the app easy to use with one hand in a busy gym. Use the same workouts and times throughout.
>
> 1. Start with how much time I have.
> 2. Start with the equipment I can use.
> 3. Start with the next workout in my plan.

Expect 12 primary frames. Each route explores a different first decision, while the workout itself stays comparable.

## Create a consistent illustration family

> Use $mobile-figma for an audio walking guide. Give me two directions with three screens each. Connect the tour list, tour detail and player. Let one direction start with time available and the other with nearby sights. Give each tour an original illustration based on something the listener will hear. Check the artwork in the smallest tour card. Keep the selected tour and playback position when I return.

Expect six primary frames. Each direction uses one representative illustration to establish the family. The player and tour detail keep the same identity, title and selection.

## Keep a familiar product recognizable

> Use $mobile-figma with the two attached Android screens.
>
> - **Mode** Restyle
> - **Iterations** 2
> - **Screens** Inbox and Message detail
> - **Direction** Keep the same app, with clearer spacing and better separation between pinned controls and content.
> - **Preserve** Brand, navigation, current controls, copy, sender names and read states.
> - **Restyle range** Close
> - **Artwork** Reuse only
> - **Destination** A new Figma Design draft
>
> For the first direction, help me find an unread message using the existing indicators. For the second, make it easier to spot the conversations I already pinned. Keep both routes connected to the same message.

Expect four primary frames. Both alternatives start from the originals.

## Leave some directions open

> Use $mobile-figma on the selected dashboard in this file. Make five alternatives of this one screen alongside the original. Keep the existing actions. In #2 help me choose which bill to pay first. In #4 help me decide whether I have enough available to pay it. Choose the other directions.

Expect five new frames. The selected source stays intact.

## Extend an existing flow

> Use $mobile-figma to restyle my grocery basket and address screens, then add an order review screen. Give me two directions, three screens each. In one, emphasize the existing delivery window selector. In the other, emphasize substitutions. Keep all prices and products unchanged. Show what happens when I edit the postcode.

Expect six primary frames and supporting keyboard states. The new screen follows the existing brand in each direction.

To check a difficult layout, add “Show how a long street name wraps at large text sizes with the keyboard open. Check that I can fix an invalid postcode without losing the rest of my address.” These layout checks do not change the primary count.

## Refine a winner

> Use $mobile-figma. Keep direction 2's interaction and layout. Borrow only the shadows and illustration style from direction 1. Apply them to all four screens in one new direction. Leave both originals alone.

Expect four additional frames. To change just one existing view, say “Revise the summary in direction 2 only.”

## Read the flow record

For interactive work, each requested route gets a result. The example below shows how to interpret a report for a hypothetical order flow.

| Direction and flow | Entry | Expected outcome | Status | Observed evidence or gap |
| --- | --- | --- | --- | --- |
| 1 · Edit address | Basket | Updated address appears in review | Played | Entered the address, saved it and returned. The revised value persisted. |
| 2 · Edit address | Basket | Updated address appears in review | Inspected | Connections and state changes were read back. Playback was unavailable. |

Only one of these two example routes was played through. A missing route is marked Unwired, an observed mismatch is Failed, and insufficient evidence is Unverified.
