# Verify the requested routes

## Before designing

For interactive work, make a short list of the outcomes the user asked to try. Start one record per requested route in each applicable direction. Include user-visible actions that finish in place, such as saving a choice. Give consequential branches their own rows when they have different outcomes. Keep this list when a direction is incomplete so that missing paths remain visible.

Treat all confirmed branches the user wants to preserve as in scope, including those inherited from components. If inserting a screen would change a protected transition, resolve that specific conflict before rewiring it.

For each route record the entry view and starting state, control and action sequence, expected visible result, the value or selection that must carry forward, and how someone returns or cancels. Derive expectations from the brief or confirmed source behavior. Distinguish intentional simulations from real service actions. Mark missing evidence before claiming a route exists.

For a static request, inspect the supplied states visually and omit playback and the route table. For a targeted revision, include affected entry points, changed paths and their immediate exits. Do not claim wider coverage.

## Verify the saved prototype

1. Locate the saved start and destination IDs. Read back each trigger, ordered action, target, overlay exit and state change. Follow every branch through to its specified outcome. Check shared instances for accidental links into another direction.
2. When presentation mode is available, start the saved direction fresh. Use the intended visible controls, without jumping to the destination through the editor. Compare the actual result to the recorded expectation. Check motion, retained input, relevant back and cancel paths, recovery and restart behavior. Observe what happens if a prerequisite is skipped. Verify that another direction starts clean.
3. Record the actual last verified step and evidence for each path, including entry or destination links where available. A screenshot of a destination alone proves nothing about how it was reached. After a repair, repeat readback and replay from entry where possible. Fresh readback can resolve an inspection finding. A failure observed during playback requires a successful replay. Recheck other paths using that component.
4. Use the strongest status supported for the entire route. Record a known missing link as Unwired and an observed wrong result as Failed. Only use Unverified when there is no conclusive finding. A known failure takes precedence over a partial success.

| Status | Evidence required |
| --- | --- |
| Played | The saved prototype was exercised end to end in presentation mode. The expected result, required state and specified exit or return all matched. |
| Inspected | Every necessary connection and state was confirmed by readback. Complete playback was unavailable or incomplete. Identify what remains unplayed. |
| Unverified | Neither complete playback nor complete readback is available. Identify the missing permission, state or step. |
| Unwired | An expected action or view is known to be missing. Name the first missing connection. |
| Failed | An observed transition, state or outcome differs from the expectation. Specify the mismatch and whether it was found in playback or inspection. |

## Report the result

Use one compact table with the columns **Direction and flow | Entry | Expected outcome | Status | Observed evidence or gap**. Link the actual entry when possible. Include the distinguishing result, such as a retained selection after returning. Keep observations short and omit private values. For a single path, a sentence containing the same fields is sufficient.

Report the number played out of the total requested interactive routes. Never roll inspected, failed, unwired or unverified rows into the played count. A multi-step flow is only as complete as its least verified required step.
