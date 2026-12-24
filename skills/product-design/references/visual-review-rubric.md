# Rendered-experience review rubric

Use this rubric to review the implemented product independently from engineering correctness. Judge complete rendered compositions at supported viewports, themes, and states against the approved prototype, task scenarios, and acceptance criteria. Include surrounding surfaces and viewport context so relationships are visible; isolated component captures cannot establish whole-screen coherence. Compare like with like: same task, data, viewport, theme, and state. A pixel difference can direct attention, but does not establish whether a design is better.

## Review coverage

Inspect each dimension and attach evidence. Do not replace findings with an overall self-assigned quality score.

1. **Product fit and identity:** visual and interaction choices suit the users, purpose, and approved direction; interface language fits the audience and product conventions.
2. **Visual craft and composition:** assess readable typographic roles, alignment, proportions, spacing, density, geometry, visual rhythm, and overall composition as relationships across the rendered surface. Check whether related elements follow shared container constraints, horizontal gutters, padding, alignment axes, and spacing rhythm, and whether the dimensions of components, triggers, overlays, and adjacent surfaces relate to their parents and neighbors. Consistency should follow shared roles; task or content differences can justify variation. Check content widths, responsive gutters, negative space, visual weight, and whether whitespace is purposeful or residual. Layouts adapt to empty, loading, pending, populated, stale, failed, offline, and successful content states rather than forcing one composition on every state. Check intentional spacing around headings, separators, disclosures, controls, and content groups. Use geometric alignment as the baseline, then assess perceived centering and balance in the rendered composition: measured edges, centers, and CSS alignment properties explain layout relationships but do not prove visual alignment. Account for visual weight, asymmetric shapes, typography, icon geometry and stroke thickness, contrast, and negative space. Check navigation indicators, icons, labels, badges, buttons, and adjacent controls as visual groups; matching numeric gaps do not guarantee even perceived rhythm. Apply optical compensation only when rendered evidence shows meaningful improvement. Asymmetry is sound when it clearly supports hierarchy, content, or task flow rather than reading as accidental drift. Users can find primary tasks and understand content relationships. Component-level conformance alone is insufficient evidence of craftsmanship.
3. **Information representation:** content, status, relationships, quantities, and changes are easy to interpret in their rendered context. Use [information necessity and microcopy](information-and-microcopy.md) for copy review, including accurate system-state messaging and essential guidance. Operational values and health cues reflect verified runtime data, with freshness and unavailable states made clear where relevant.
4. **Interaction continuity and state clarity:** controls behave predictably, feedback is immediate and accurate, and progressive disclosure does not hide needed capability. Prioritize frequent actions; contextual menus, hover or focus actions, selection-aware controls, and inline editing remain discoverable with keyboard and touch equivalents. Prefer reversible actions with undo when safe, and add shortcuts or command interfaces when repeated tasks warrant them. Inspect open menus and popovers in relation to their triggers and nearby surfaces, including alignment, collision handling, and available space. Review complete sequences from user intent through outcome and return to productive work. Distinguish acceptance and execution from confirmed success, partial success, failure, and uncertainty; evaluate feedback against established outcome evidence. Check whether the interface reconciles affected data, selection, focus, actions, pending indicators, and temporary feedback; whether completion demands unnecessary acknowledgement; whether context is preserved; and whether unresolved exceptions and recovery remain accessible. Across sequences, also check useful scroll position and input, localized updates, and unintended flicker, layout shifts, remounts, misleading transient states, stale controls, or disruption to unaffected elements.
5. **Spatial and system coherence:** geometry remains stable across related views, navigation, and asynchronous state changes, except for intentional transitions. Review routes together as one product. Shell, navigation, headers, toolbars, content, and contextual panels form a coherent composition. Application-shell landmarks and primary or secondary controls stay predictable across expanded, collapsed, and responsive states. Check that shared alignment and surface relationships remain recognizable across supported viewport sizes, interaction states, and appearance modes even when layouts adapt. Scroll boundaries, overflow, clipping, and surface transitions do not create abrupt or broken regions. Borders, shadows, gradients, and masks clarify legibility or continuity instead of adding arbitrary decoration. Independent scrolling and persistent account or workspace controls support the task where appropriate. Equivalent elements retain clear visual relationships while task, content, hierarchy, or platform needs justify differences. Shared tokens and rules do not compete for equivalent purposes, and approved baselines outside scope remain intact.
6. **Responsive and accessible use:** the interface adapts to supported viewports and inputs with usable focus, semantics, contrast, non-color cues, zoom, and motion behavior. Collapsed navigation preserves capability through accessible names, tooltips where useful, keyboard navigation, and visible focus. Transitions are restrained and respect reduced-motion preferences.
7. **Subtractive quality:** features, metrics, workflows, controls, and visible details serve a user or operational need. Remove, combine, or relocate elements when evidence supports it, while preserving useful context, required capability, accessibility, and safeguards.

## Evidence and findings

Choose representative routes and component instances that cover core tasks, shared patterns, and meaningful variants across the workspace. Inspect the complete composition, including adjacent surfaces and container context. For shells, include expanded and collapsed navigation, hover, focus, active, open menus and popovers, and responsive states where supported. For controls under review, include selected, loading, and expanded states where supported. Compare actual renders under matched content, viewport, appearance mode, and interaction state, and review the captures together. When checking spatial relationships, inspect the actual bounding rectangles of relevant elements and their containers, together with computed styles that explain dimensions, margins, padding, gaps, positioning, and overflow. Use this evidence to verify gutters, alignment axes, shared constraints, and trigger-to-overlay placement. Treat these measurements as geometric evidence, not proof of optical balance; also compare apparent centers, visual weight, and spacing in the rendered composition. If these measurements or relevant states cannot be inspected, mark the affected claim unverified. For each core task, record the scenario, expected outcome, observed outcome, and rendered captures. For completion flows, capture the relevant transition from request to established outcome and the resulting ready, recovery, or next-action state; distinguish verified behavior from unverified system outcomes. Use screenshots to inspect static composition. Use recordings or frame-level instrumentation to inspect temporal behavior; a screenshot cannot establish whether an interaction flickered, shifted layout, lost focus, or disrupted unaffected elements. For each material issue, record:

- **Evidence:** screen or recording, route, viewport, appearance mode, state, data, and task step.
- **Observation:** what the user sees or cannot do.
- **Impact:** confusion, delay, error, exclusion, or lost confidence.
- **Comparison:** how it differs from the approved prototype or acceptance criterion.
- **Sequence evidence:** for temporal issues, link the recording or frame observations and identify when the change occurred.
- **Cause:** the design or implementation decision that produced the result.
- **Action:** the smallest correction that resolves the cause while preserving the approved direction.
- **Regression risk:** related screens, states, or baselines to recheck.

Use **meets criteria**, **revision required**, or **unverified** for each dimension. Support each disposition with observations and rendered evidence. Use task metrics only when the measure, scenario, and conditions are documented; do not invent numeric aesthetic ratings.

### Sequence validation

Evaluate the whole interaction sequence, not just its final screenshot. Ask:

- Does the user know whether the intended outcome was achieved?
- Does completion require unnecessary additional interaction?
- Is the interface ready for the next meaningful task?
- Are successful outcomes distinguished from unresolved exceptions?
- Have temporary states and stale actions been reconciled?
- Does the experience preserve context and support recovery?

Use applicable representative scenarios to check the guidance against different consequences and durations:

- **Saving settings:** distinguish a locally changed value from a confirmed save when that distinction matters; inspect whether the edited state, focus, and available actions reconcile without redundant confirmation.
- **Creating resources:** establish success before presenting the resource as created; inspect whether list or detail state updates and whether staying, opening the result, or returning best supports the user's continuation.
- **Importing packages:** distinguish accepted and in-progress work from completion; inspect aggregate success, individually actionable failures or conflicts, and access to recovery.
- **Bulk operations:** inspect collective success feedback, visible exceptions, and reconciliation of affected rows, selections, and actions.
- **Deleting records:** inspect confirmation and receipt or undo in proportion to consequence and reversibility; after the outcome, check stale rows and controls, focus, and recovery.
- **Long-running asynchronous tasks:** inspect accepted, progress, final, partial, failed, and uncertain states as applicable; check status access and recovery after navigation or interruption, and whether the user's context is preserved.

These are review examples, not universal interaction prescriptions. Choose the sequence and evidence that fit the product's actual operation and user task.

## Acceptance criteria

- Core tasks meet agreed outcomes under representative conditions, and comparisons use current renders of the approved baseline and implementation.
- The experience preserves necessary capability and context, supports accessible and responsive use, and works coherently across affected routes, states, and flows.
- Resolve material findings and blockers; mark unavailable evidence unverified. Keep visual, engineering, and human-acceptance dispositions separate.
