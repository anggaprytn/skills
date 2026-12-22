# Rendered-experience review rubric

Use this rubric to review the implemented product independently from engineering correctness. Judge actual renders at supported viewports, themes, and states against the approved prototype, task scenarios, and acceptance criteria. Compare like with like: same task, data, viewport, theme, and state. A pixel difference can direct attention, but does not establish whether a design is better.

## Review coverage

Inspect each dimension and attach evidence. Do not replace findings with an overall self-assigned quality score.

1. **Product fit and identity:** visual and interaction choices suit the users, purpose, and approved direction, including natural, consistent interface language and context-appropriate capitalization for the product's identity, language, and platform.
2. **Visual craft and composition:** assess readable typographic roles, alignment, proportions, spacing, density, geometry, visual rhythm, and overall composition as relationships across the rendered surface. Check content widths, responsive gutters, negative space, visual weight, and whether whitespace is purposeful or residual. Layouts adapt to empty, loading, pending, populated, stale, failed, offline, and successful content states rather than forcing one composition on every state. Check intentional spacing around headings, separators, disclosures, controls, and content groups. Users can find primary tasks and understand content relationships. Component-level conformance alone is insufficient evidence of craftsmanship.
3. **Information representation:** content, status, relationships, quantities, and changes are easy to interpret. Copy is minimum sufficient: redundant descriptions, subtitles, helper text, and labels are removed when hierarchy, composition, or familiar controls already communicate purpose; essential guidance for comprehension, accessibility, informed decisions, security, or recovery remains. Timestamps, durations, quantities, file sizes, monetary values, percentages, and statuses use readable, consistent, context-appropriate formats while preserving precision where needed; raw technical representations do not obscure meaning. Operational values and health cues reflect verified runtime data, with freshness and unavailable states made clear where relevant.
4. **Interaction continuity and state clarity:** controls behave predictably, feedback is immediate and accurate, and progressive disclosure does not hide needed capability. Prioritize frequent actions; contextual menus, hover or focus actions, selection-aware controls, and inline editing remain discoverable with keyboard and touch equivalents. Prefer reversible actions with undo when safe, and add shortcuts or command interfaces when repeated tasks warrant them. Popovers stay aligned to their triggers and adjust to available space. Across complete sequences, check preservation of useful scroll position, selection, focus, and input; localized updates; actionable recovery; and unintended flicker, layout shifts, remounts, misleading transient states, or disruption to unaffected elements.
5. **Spatial and system coherence:** geometry remains stable across related views, navigation, and asynchronous state changes, except for intentional transitions. Review routes together as one product. Shell, navigation, headers, toolbars, content, and contextual panels form a coherent composition. Application-shell landmarks and primary or secondary controls stay predictable across expanded, collapsed, and responsive states. Scroll boundaries, overflow, clipping, and surface transitions do not create abrupt or broken regions. Borders, shadows, gradients, and masks clarify legibility or continuity instead of adding arbitrary decoration. Independent scrolling and persistent account or workspace controls support the task where appropriate. Equivalent elements retain clear visual relationships while task, content, hierarchy, or platform needs justify differences. Shared tokens and rules do not compete for equivalent purposes, and approved baselines outside scope remain intact.
6. **Responsive and accessible use:** the interface adapts to supported viewports and inputs with usable focus, semantics, contrast, non-color cues, zoom, and motion behavior. Collapsed navigation preserves capability through accessible names, tooltips where useful, keyboard navigation, and visible focus. Transitions are restrained and respect reduced-motion preferences.
7. **Subtractive quality:** visible elements earn their place without removing useful context, capability, or orientation. Borders, arbitrary one-off spacing, and repeated treatments preserve clarity or capability rather than add redundant emphasis.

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

- Every core task has a recorded outcome under representative conditions, and required tasks complete as agreed.
- The rendered hierarchy and composition match the approved direction and make task priorities clear.
- Interface language and capitalization fit the product's identity, language, and platform; readable typographic roles, alignment, proportions, intentional spacing, density, geometry, rhythm, and section composition work together beyond component-level conformance.
- Equivalent elements maintain coherent visual relationships, with differences justified by task, content, hierarchy, or platform rather than mechanical sameness.
- Competing tokens and equivalent styling rules are consolidated at their shared source. Unnecessary borders, arbitrary one-off fixed spacing, and redundant treatments are removed without loss of clarity or capability.
- Rendered comparisons cover representative routes, component instances, supported viewports, themes, navigation states, and empty, loading, pending, populated, stale, failed, offline, or successful states that affect composition; they support a coherent workspace-level judgment.
- Navigation preserves task capability, stable landmarks, and predictable control relationships across expanded, collapsed, and responsive states; contextual menus and popovers remain discoverable and avoid obscuring essential controls or content.
- Shell controls retain readable labels, usable hit areas, keyboard access, visible focus, and reduced-motion behavior across the states where they appear.
- Interaction sequences preserve useful scroll, selection, focus, and input context through navigation and updates, with localized changes, prompt feedback, actionable recovery, and no unintended flicker, shifts, remounts, misleading states, or disruption to unaffected elements. Recoverable failures preserve user input, and useful preferences persist where justified.
- Frequently used actions are easy to reach; secondary actions are disclosed contextually with accessible keyboard and touch paths. Undo, shortcuts, and command interfaces appear only when they improve the task.
- Asynchronous and failure states represent actual conditions, preserve useful content and input where appropriate, and provide clear recovery. Empty states give users a meaningful next action.
- Dates, durations, quantities, file sizes, monetary values, percentages, and statuses are consistently formatted for the context, with exact precision retained where it matters.
- Geometry stays spatially consistent across related surfaces, navigation, and asynchronous changes unless a transition is intentional.
- Settings form a coherent task-oriented workspace where present: categories make sense, search is included only when useful, labels remain clearly paired with consistently shaped controls, contextual edits have predictable return paths, and forms or cards do not fragment tasks unnecessarily.
- Ambient operational indicators appear only when useful and communicate verified, actionable state with accessible cues; detailed information is disclosed contextually, and indicators remain relevant and well placed across responsive and interaction states.
- Responsive and accessibility checks pass for supported viewports and input modes.
- When shared components or interaction patterns change, their related surfaces and flows are rechecked; unrelated approved baselines remain intact.
- No unresolved blocker or major finding remains.

Visual, engineering, and human-acceptance dispositions are separate. A passing build does not establish visual quality, and agent review does not establish human acceptance. When final acceptance is in scope, record it only after explicit human approval of the actual rendered product; otherwise distinguish pending or not requested from accepted. Correct behavior does not pass if the render misses the approved baseline.
