# Rendered-experience review rubric

Use this rubric to review the implemented product independently from engineering correctness. Judge actual renders at supported viewports, themes, and states against the approved prototype, task scenarios, and acceptance criteria. Compare like with like: same task, data, viewport, theme, and state. A pixel difference can direct attention, but does not establish whether a design is better.

## Review coverage

Inspect each dimension and attach evidence. Do not replace findings with an overall self-assigned quality score.

1. **Product fit and identity:** visual and interaction choices suit the users, purpose, and approved direction.
2. **Hierarchy and composition:** users can find primary tasks and understand relationships through intentional emphasis, typography, geometry, and spacing.
3. **Information representation:** content, status, relationships, quantities, and changes are easy to interpret.
4. **Interaction and state clarity:** controls behave predictably, feedback is clear, and progressive disclosure does not hide needed capability.
5. **System-wide coherence:** changed surfaces and states feel like one product; approved patterns outside scope remain intact.
6. **Responsive and accessible use:** the interface adapts to supported viewports and inputs with usable focus, semantics, contrast, non-color cues, zoom, and motion behavior.
7. **Subtractive quality:** visible elements earn their place without removing useful context, capability, or orientation.

## Evidence and findings

For each core task, record the scenario, expected outcome, observed outcome, and rendered captures. For each material issue, record:

- **Evidence:** screen or recording, route, viewport, theme, state, data, and task step.
- **Observation:** what the user sees or cannot do.
- **Impact:** confusion, delay, error, exclusion, or lost confidence.
- **Comparison:** how it differs from the approved prototype or acceptance criterion.
- **Cause:** the design or implementation decision that produced the result.
- **Action:** the smallest correction that resolves the cause while preserving the approved direction.
- **Regression risk:** related screens, states, or baselines to recheck.

Use **meets criteria**, **revision required**, or **unverified** for each dimension. Support each disposition with observations and rendered evidence. Use task metrics only when the measure, scenario, and conditions are documented; do not invent numeric aesthetic ratings.

## Acceptance criteria

- Every core task has a recorded outcome under representative conditions, and required tasks complete as agreed.
- The rendered hierarchy and composition match the approved direction and make task priorities clear.
- Interaction feedback and relevant states are predictable and preserve required capability.
- Responsive and accessibility checks pass for supported viewports and input modes.
- Changed surfaces are coherent with the product system; unrelated approved baselines remain intact.
- No unresolved blocker or major finding remains.

Visual acceptance is independent of build or test status. A visually strong screen does not pass if behavior is broken; correct behavior does not pass if the rendered experience misses the approved baseline.
