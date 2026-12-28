# Creative transfer and fidelity

Read this when an approved prototype, reference, screenshot, recording, or exploratory artifact needs to guide implementation, especially when the implementer may not have the original artifact. Use only as much detail as the experience needs.

## Distill the direction

Inspect approved rendered states and interactions, plus source, assets, and rendering logic when available. A still image establishes one composition, not behavior. Separate what is directly observable or approved from inference; name any missing evidence instead of inventing it.

Write a standalone brief that preserves the decisions another agent needs to recreate the experience:

- The creative thesis, conceptual intent, and intended product impression.
- Composition, focal point, reading order, scale, and spatial hierarchy across important viewports.
- Typography, color, material, lighting, depth, imagery, and the visual discipline that relates them.
- Signature artwork and the visual or rendering principles that make it distinctive, not just its asset name or implementation technology.
- Motion and interaction meaning: trigger, anchored elements, what changes, choreography, timing character, settled state, and interruption or reversal behavior.
- Small details that materially affect perceived craft, plus essential constraints and areas where implementation can vary.

Include only distinctions that affect the result. The brief is sufficient when another implementer can reproduce the intended first frame and important interactions without relying on the original reference, while understanding what may be interpreted freely.

Separate **creative invariants** from **incidental implementation choices**. Invariants preserve the concept, recognizable composition, hierarchy, visual relationships, motion character, or quality-bearing details. A library, DOM structure, or rendering path is incidental only when changing it does not weaken those results. When a constraint prevents copying a technique, transfer its perceptual principle and verify the result; do not discard craft merely because the original structure is inconvenient.

## Choose how to preserve the work

Choose native recreation when the reference communicates a direction whose intent can be carried into the existing product. Choose direct or selective porting when original artwork, rendering logic, or animation contains craft that would be costly or lossy to recreate. Isolate a visual component when that preserves the result without compromising the host application's responsibilities. Weigh fidelity against maintainability, accessibility, performance, resource use, and the existing stack; no one route is mandatory.

The approved prototype or reference may define visual intent. The existing application remains authoritative for supported capabilities, business logic, security, and operational behavior. Do not invent functionality or change security policy to match a visual artifact.

In production, preserve the selected artistic identity and experiential fidelity while engineering for performance, accessibility, reliability, maintainability, and resource use. Provide a graceful fallback when rendering or media can fail, but do not silently replace approved artwork with a substantially inferior approximation. If a production constraint requires a material creative compromise, explain the trade-off and resolve the direction before substituting it.

When preserving an approved experience, compare implementation and reference through rendered captures and recordings in matched states and conditions. Review structural, visual, and experiential fidelity together. Cleaner code or more sophisticated rendering does not prove improvement: identify creative regression, retain successful decisions, and revert refinements when evidence shows they weaken the original identity or experience. If the source or a needed state is unavailable, state the fidelity limit clearly.
