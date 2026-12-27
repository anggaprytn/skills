# Motion and visual performance

Read this reference when a direction relies on animation, media, Canvas, WebGL, procedural artwork, or another resource-intensive visual treatment. Start from a complete static composition. Motion may clarify behavior or materially strengthen identity, atmosphere, emotional resonance, or visual continuity; leave it out when it adds no value for this surface.

## Direct motion as interaction

Make visual behavior part of the product's identity. Connect movement, procedural systems, material changes, spatial choreography, or original artwork to a product meaning, state, relationship, action, or consequence. A treatment may communicate through atmosphere as well as literal explanation, but its character should follow the creative thesis rather than arrive as a generic effect.

For each meaningful sequence, state the user or system trigger, what changes, what stays spatially anchored, the settled state, and how the sequence behaves when interrupted, reversed, resized, navigated away from, or revisited. Make controls remain findable and usable throughout. Respect reduced-motion preferences at startup and when they change; provide a coherent accessible static composition and keyboard or touch equivalents for meaningful interaction.

## Design the first frame and transitions

Treat initialization, loading, hydration, asset readiness, reveals, and the settled state as one designed experience. Avoid unintended theme flashes, blank artwork regions, abrupt reveals, layout shifts, or loading overlays that add no useful information. Reserve space for delayed assets and show a coherent static composition while optional media or artwork becomes ready. Keep essential interactions immediately available whenever application state permits; if an operation genuinely blocks access, reflect its real state without staging progress or success.

Avoid motion that blocks reading or action, steals focus, changes unrelated elements, repeats without a reason, or hides essential content. If a user can begin a task immediately, the animation must not make them wait.

## Implement for resilience

- Choose a technique for the composition, not for novelty. Use simpler browser-native drawing and transitions when they meet the need; use heavier rendering only when the result materially benefits.
- Keep decorative layers out of hit testing and the accessibility tree. Provide accessible interface controls and meaningful text alternatives for important content.
- Preserve a useful static composition and graceful degradation when motion, media, or advanced rendering is unavailable. Reduced motion should remove or simplify movement without removing meaning or access.
- Prevent unexpected layout movement as artwork and media load. Reserve geometry, respect aspect ratios, and keep essential content independent of visual assets.
- Keep nonessential assets off the critical path. Load appropriate sizes and formats, handle unavailable assets, and preserve a useful fallback.
- Stop unnecessary work when scenes are hidden or offscreen. Release listeners, timers, animation loops, media, and graphics resources when no longer needed. Let users pause or exit continuous experiences.
- Define performance budgets for the actual surface and representative devices. Measure startup, layout stability, input responsiveness, resource use, and behavior at rest where relevant. Do not treat a target as a result.

Check the rendered experience with motion enabled and reduced, during interruption and resume, and on constrained viewports or devices appropriate to the audience. If a technique cannot degrade accessibly or perform within the project's constraints, choose a simpler treatment.
