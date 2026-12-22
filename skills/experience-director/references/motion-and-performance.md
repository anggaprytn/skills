# Motion and visual performance

Read this reference when a direction relies on animation, media, Canvas, WebGL, or another resource-intensive visual treatment. Start from a complete static composition. Motion may clarify behavior or materially strengthen identity, atmosphere, emotional resonance, or visual continuity; leave it out when it adds no value for this surface.

## Direct motion as interaction

For each meaningful sequence, state the user or system trigger, what changes, what stays spatially anchored, the settled state, and how the sequence behaves when interrupted, reversed, resized, navigated away from, or revisited. Make controls remain findable and usable throughout. Respect reduced-motion preferences at startup and when they change; provide a coherent static result and keyboard or touch equivalents for meaningful interaction.

Avoid motion that blocks reading or action, steals focus, changes unrelated elements, repeats without a reason, or hides essential content. If a user can begin a task immediately, the animation must not make them wait.

## Implement for resilience

- Choose a technique for the composition, not for novelty. Use simpler browser-native drawing and transitions when they meet the need; use heavier rendering only when the result materially benefits.
- Keep decorative layers out of hit testing and the accessibility tree. Provide accessible interface controls and meaningful text alternatives for important content.
- Prevent unexpected layout movement as artwork and media load. Reserve geometry, respect aspect ratios, and keep essential content independent of visual assets.
- Keep nonessential assets off the critical path. Load appropriate sizes and formats, handle unavailable assets, and preserve a useful fallback.
- Stop unnecessary work when scenes are hidden or offscreen. Release listeners, timers, animation loops, media, and graphics resources when no longer needed. Let users pause or exit continuous experiences.
- Define performance budgets for the actual surface and representative devices. Measure startup, layout stability, input responsiveness, resource use, and behavior at rest where relevant. Do not treat a target as a result.

Check the rendered experience with motion enabled and reduced, during interruption and resume, and on constrained viewports or devices appropriate to the audience. If a technique cannot degrade accessibly or perform within the project's constraints, choose a simpler treatment.
