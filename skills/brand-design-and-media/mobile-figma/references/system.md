# Keep the product coherent across directions

## Separate product rules from visual choices

Use a small working inventory of shared roles, their values or behavior in each direction and any user-approved exceptions. Use existing library names where available. No separate design-system board is needed.

| Level | What to decide | What to check |
| --- | --- | --- |
| Shared product | Screen purposes, terminology, real data, semantic status meanings, commitment rules, core destinations and accessibility expectations | The same item, action and outcome remain recognizable across alternatives. Preserve existing brand and navigation locks. |
| Direction | First decision, layout rhythm, type roles, color roles, materials, icon family, illustration treatment and signature behavior | Each deliberate difference serves the direction. Consistency does not require identical visual values across independent concepts. |
| Component | Anatomy, content sizing, touch area, selection, error, loading, disabled and pressed feedback where relevant | The same control behaves consistently on every view where it appears. |
| Exception | The screen, component and reason for a local variation | A one-off change does not alter other screens or erase a protected source detail. |

## Build with a clear owner for each decision

1. Inspect the product library before creating local equivalents. Reuse matching instances and the original semantic roles. For a new product define only the type, action, text, surface, spacing, radius and elevation roles the requested screens use.
2. Where alternatives share anatomy, use common component properties, styles and role bindings. Apply direction-specific values through scoped modes or styles when supported. If structure or behavior truly differs, use a separate component for that direction. Scope prototype destinations and temporary state independently even when the appearance is shared.
3. Keep shared instances connected. Use overrides for content and exposed properties for meaningful variants. Avoid editing shared masters to solve a local problem. If the integration cannot bind a role, use consistent editable values and identify that limitation.

## Compare the built frames

- **Along each flow**, inspect the first and last uses of recurring controls and every intentional override. Compare role bindings, hierarchy, icon weight, spacing, corners, elevation, motion and feedback. The chosen item and progress must be intelligible at the next step.
- **Across corresponding views**, compare facts, units, control meaning, error handling and protected brand traits. Check that the planned decisions still differ. A change in presentation cannot silently change a price, default choice or consequence.
- **After revisions**, inspect affected instances and neighboring directions. Check that switching a mode, copying an instance or fixing a component has not leaked appearance, state or destinations into another row. Fix drift at the narrowest responsible level and recheck dependents.
