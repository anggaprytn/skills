# Rendered-experience review rubric

Use this reference during the independent visual review. Judge the implemented experience at its real target viewports and states, in the context of the approved direction and the user's task. Cite a rendered capture and task scenario for each material finding.

## Rating scale

| Rating | Meaning |
| --- | --- |
| 0 — Fails | A core task, important information, or essential interaction is unusable or inaccessible. |
| 1 — Weak | The product creates serious confusion, inconsistency, or avoidable effort. |
| 2 — Needs work | The task is possible, but a noticeable flaw weakens clarity, craft, or confidence. |
| 3 — Strong | The experience is coherent, clear, usable, and well resolved for its context. |
| 4 — Exceptional | The design expresses a distinctive product identity while making the task feel notably clear, considered, and effortless. |

## Review dimensions

Score each dimension separately and record concise evidence.

1. **Product fit and identity:** the visual and interaction choices suit the product's users, purpose, and approved identity.
2. **Hierarchy and composition:** users can find the primary task and understand relationships through intentional emphasis, typography, geometry, and spacing.
3. **Information representation:** content, status, relationships, quantities, and changes are represented in ways that make meaning easy to understand.
4. **Interaction and state clarity:** controls behave predictably and provide clear feedback across relevant states; progressive disclosure reduces noise without hiding needed capability.
5. **System-wide coherence:** changed surfaces, shared components, and states feel like one product; approved patterns outside scope remain intact.
6. **Responsive and accessible use:** the experience adapts to supported viewports and input modes, with usable focus, semantics, contrast, non-color cues, zoom, and motion behavior.
7. **Subtractive quality:** each visible element earns its place; removing clutter has not removed useful context, capability, or orientation.

## Finding format

For each issue, record:

- **Evidence:** screenshot or recording, viewport, state, and task step.
- **Observation:** what a user sees or cannot do.
- **Impact:** the resulting confusion, delay, error, exclusion, or loss of confidence.
- **Cause:** the design or implementation decision that produces the result.
- **Action:** the smallest correction that resolves the cause while preserving the approved direction.
- **Regression risk:** related screens, states, or baselines that need another check.

Prioritize blockers that prevent task completion, create data or safety risk, or exclude a user from an essential flow. Treat a major issue as a failed acceptance criterion. Fix moderate issues when they harm coherence or repeat across the product; record minor polish only when it has a clear user or identity benefit.

## Acceptance bar

- No dimension is below **3**.
- Product fit and identity or hierarchy and composition reaches **4**, with that strength serving the product's users and task rather than adding decoration or effort.
- No unresolved blocker or major finding remains.
- Required interactions and accessibility checks pass at representative supported viewports.
- The rendered product honors the approved visual baseline, including areas outside the changed scope.

Visual acceptance is independent of build or test status. A visually strong screen does not pass if its behavior is broken; correct behavior does not pass if the rendered experience misses the approved direction.
