# Rendered-experience review rubric

Use this rubric to review the implemented product independently from engineering correctness. Judge actual renders at supported viewports, themes, and states against the approved prototype, task scenarios, and acceptance criteria. Compare like with like: same task, data, viewport, theme, and state. A pixel difference can direct attention, but does not establish whether a design is better.

## Review coverage

Inspect each dimension and attach evidence. Do not replace findings with an overall self-assigned quality score.

1. **Product fit and identity:** visual and interaction choices suit the users, purpose, and approved direction; interface language fits the audience and product conventions.
2. **Visual craft and composition:** assess readable typographic roles, alignment, proportions, spacing, density, geometry, visual rhythm, and overall composition as relationships across the rendered surface. Check content widths, responsive gutters, negative space, visual weight, and whether whitespace is purposeful or residual. Layouts adapt to empty, loading, pending, populated, stale, failed, offline, and successful content states rather than forcing one composition on every state. Check intentional spacing around headings, separators, disclosures, controls, and content groups. Users can find primary tasks and understand content relationships. Component-level conformance alone is insufficient evidence of craftsmanship.
3. **Information representation:** content, status, relationships, quantities, and changes are easy to interpret in their rendered context. Use [information necessity and microcopy](information-and-microcopy.md) for copy review, including accurate system-state messaging and essential guidance. Operational values and health cues reflect verified runtime data, with freshness and unavailable states made clear where relevant.
4. **Interaction continuity and state clarity:** controls behave predictably, feedback is immediate and accurate, and progressive disclosure does not hide needed capability. Prioritize frequent actions; contextual menus, hover or focus actions, selection-aware controls, and inline editing remain discoverable with keyboard and touch equivalents. Prefer reversible actions with undo when safe, and add shortcuts or command interfaces when repeated tasks warrant them. Popovers stay aligned to their triggers and adjust to available space. Across complete sequences, check preservation of useful scroll position, selection, focus, and input; localized updates; actionable recovery; and unintended flicker, layout shifts, remounts, misleading transient states, or disruption to unaffected elements.
5. **Spatial and system coherence:** geometry remains stable across related views, navigation, and asynchronous state changes, except for intentional transitions. Review routes together as one product. Shell, navigation, headers, toolbars, content, and contextual panels form a coherent composition. Application-shell landmarks and primary or secondary controls stay predictable across expanded, collapsed, and responsive states. Scroll boundaries, overflow, clipping, and surface transitions do not create abrupt or broken regions. Borders, shadows, gradients, and masks clarify legibility or continuity instead of adding arbitrary decoration. Independent scrolling and persistent account or workspace controls support the task where appropriate. Equivalent elements retain clear visual relationships while task, content, hierarchy, or platform needs justify differences. Shared tokens and rules do not compete for equivalent purposes, and approved baselines outside scope remain intact.
6. **Responsive and accessible use:** the interface adapts to supported viewports and inputs with usable focus, semantics, contrast, non-color cues, zoom, and motion behavior. Collapsed navigation preserves capability through accessible names, tooltips where useful, keyboard navigation, and visible focus. Transitions are restrained and respect reduced-motion preferences.
7. **Subtractive quality:** features, metrics, workflows, controls, and visible details serve a user or operational need. Remove, combine, or relocate elements when evidence supports it, while preserving useful context, required capability, accessibility, and safeguards.

## Evidence and findings

Choose representative routes and component instances that cover core tasks, shared patterns, and meaningful variants across the workspace. For shells, include expanded, collapsed, hover, focus, active, menu-open, and responsive states where supported. Compare actual renders under matched content, viewport, theme, and state, and review the captures together. For each core task, record the scenario, expected outcome, observed outcome, and rendered captures. Use screenshots to inspect static composition. Use recordings or frame-level instrumentation to inspect temporal behavior; a screenshot cannot establish whether an interaction flickered, shifted layout, lost focus, or disrupted unaffected elements. For each material issue, record:

- **Evidence:** screen or recording, route, viewport, theme, state, data, and task step.
- **Observation:** what the user sees or cannot do.
- **Impact:** confusion, delay, error, exclusion, or lost confidence.
- **Comparison:** how it differs from the approved prototype or acceptance criterion.
- **Sequence evidence:** for temporal issues, link the recording or frame observations and identify when the change occurred.
- **Cause:** the design or implementation decision that produced the result.
- **Action:** the smallest correction that resolves the cause while preserving the approved direction.
- **Regression risk:** related screens, states, or baselines to recheck.

Use **meets criteria**, **revision required**, or **unverified** for each dimension. Support each disposition with observations and rendered evidence. Use task metrics only when the measure, scenario, and conditions are documented; do not invent numeric aesthetic ratings.

## Acceptance criteria

- Core tasks meet agreed outcomes under representative conditions, and comparisons use current renders of the approved baseline and implementation.
- The experience preserves necessary capability and context, supports accessible and responsive use, and works coherently across affected routes, states, and flows.
- Resolve material findings and blockers; mark unavailable evidence unverified. Keep visual, engineering, and human-acceptance dispositions separate.
