---
name: product-design
description: Design, evaluate, refine, or fundamentally reset software-product experiences through research, diagnosis, exploration, interactive prototyping, human approval, implementation, and rendered validation. Use for greenfield product design, interface refinement, and product-wide redesign.
license: MIT
---

# Product Design & Visual Craftsmanship

Use this skill when the product's interface, interaction model, or visual identity needs to be designed or changed. Work from user tasks and product context, not a preset aesthetic. Choose tools and implementation methods that fit the host product; this workflow does not assume a particular stack, device, design system, or visual style.

## Choose the operating mode

- **Greenfield design:** establish the product's identity, structure, and interaction patterns from its users, tasks, content, and constraints. There is no approved visual baseline yet.
- **Design refinement:** improve a defined area while preserving the existing approved identity and successful patterns. Record the baseline and limit changes to the agreed scope.
- **Product design reset:** reconsider an inadequate visual or interaction direction at its root. Identify which product capabilities, content, and proven patterns must survive; state the reset boundary before exploring replacements.

Infer the mode from the request when its meaning is clear. Ask only when choosing between refinement and reset would materially change the approved identity or scope. Record the mode, affected surfaces, primary users and tasks, platform constraints, and relevant baseline before design work.

## Working rules

- **Design before implementation.** Diagnose and explore the rendered experience first. Use a bounded prototype to resolve design questions; do not start broad production implementation before the human approval gate.
- **Explore before committing.** Compare structurally different compositions using the same task, content, and constraints. Color or typography swaps alone do not count as materially different directions.
- **Make the product coherent as a whole.** Align navigation, information, components, feedback, and states across the approved scope. Do not use a local redesign as permission to restyle unrelated surfaces.
- **Reduce cognitive load while preserving capability.** Clarify task hierarchy, group related information, remove competing detail, and reveal more when it becomes relevant. Keep important actions and advanced capability findable and usable.
- **Keep claims traceable.** Separate observed evidence from interpretation. Tie proposed changes to user tasks, research, or a clearly labelled hypothesis.
- **Verify the rendered experience.** Source code, mockups, and screenshots from one state cannot prove that the implemented product looks or works correctly across its real states and viewports.
- **Preserve approved baselines.** Treat the selected prototype and existing approved patterns as references during implementation. If implementation exposes a conflict that changes the approved direction, return to the approval gate.

## Workflow and decision gates

### 1. Understand the product and audit the rendered experience

**Do:** establish the operating mode, scope, user goals, core tasks, content, platform constraints, and what success means. For an existing product, run the real interface and inspect its important flows, hierarchy, content density, responsive behavior, and empty, loading, populated, error, and success states as relevant. Record the current experience with reproducible screenshots or equivalent captures. For greenfield work, inspect available product evidence and explicitly mark assumptions where no rendered baseline exists.

**Deliver:** a short product brief, task map, scope boundary, baseline captures where available, and a list of observations separated from assumptions.

**Gate:** the primary user and task are concrete enough to compare design choices. Resolve missing product facts only when they would change the direction. If an existing product cannot be inspected or its capabilities inventoried, keep baseline and preservation claims provisional, request the missing screens, flows, or capability list, and limit approval to prototype exploration until those facts are confirmed.

### 2. Research relevant products and design systems

**Do:** select a small, purposeful set of leading products that solve similar tasks or demonstrate a relevant interaction pattern, plus established design systems that fit the product's platform and needs. Inspect the actual task-relevant surfaces, behavior, and states when accessible. Record what each reference does, the user problem it addresses, and whether it transfers to this product. Note the source URL and access date for external references. Do not copy a product's identity or treat popularity as evidence of fit.

**Deliver:** a compact reference matrix of observed patterns, transferable ideas, limitations, and open questions. If no established system fits, say so and derive the system from product requirements.

**Gate:** evidence tests the important assumptions from the audit and includes meaningful alternatives where the design space is uncertain.

### 3. Diagnose root causes

**Do:** trace symptoms to causes across task structure, information architecture, hierarchy, composition, content, interaction, state feedback, responsiveness, accessibility, and system inconsistency. Reproduce each important issue in the rendered product and distinguish evidence from hypotheses. Prioritize by user impact, frequency, and confidence. Identify what to remove, change, and preserve; avoid treating personal taste as a root cause.

**Deliver:** a ranked diagnosis where each priority issue includes its evidence, user impact, likely cause, and design opportunity.

**Gate:** the proposed opportunities address the causes of the observed friction and preserve capabilities users still need.

### 4. Set creative direction and product identity

**Do:** express the product promise and intended user impression in a concise direction. Turn that into a few practical design principles for hierarchy, typography, geometry, composition, density, color meaning, imagery, motion, and content tone as relevant. Let product purpose and users determine those choices; do not impose a universal palette, font, component style, or trend. For refinement, distinguish identity anchors from changeable details. For a reset, name the parts of the old direction that are being replaced and the product capabilities that remain.

**Deliver:** a direction statement, design principles, scope and preservation boundaries, and the key trade-offs the direction makes.

**Gate:** the direction explains how the product should feel and function, and each principle can guide a visible design decision.

### 5. Explore materially different compositions

**Do:** create at least two distinct design concepts for the same representative task, content, and target viewport. Vary meaningful structure such as navigation, information grouping, visual priority, density, or page composition. Keep fidelity and constraints comparable so the concepts can be judged fairly. Show how each handles the critical task and the content users need to understand.

**Deliver:** side-by-side compositions with short annotations explaining the hierarchy, interaction model, strengths, risks, and fit to the product direction.

**Gate:** the proposed direction is selected for prototyping because it best supports the tasks and product identity; unresolved trade-offs are explicit.

### 6. Build a high-fidelity interactive prototype

**Do:** prototype the critical journey at a fidelity that makes layout, typography, content, and interactions judgeable. Use the best available design or development environment, keeping experimental work bounded from production changes. Include realistic content and the states that influence decisions, such as empty, validation, success, and failure. Make the relevant controls and transitions work. Check at expected viewport classes and run task scenarios; observe whether users can understand what to do and what happened, rather than asking only which concept they prefer. After a prototype change, rerun the affected scenarios and viewport checks before presenting it.

**Deliver:** a runnable or clickable prototype, task scenarios, representative state and viewport captures, and findings that changed or confirmed the design.

**Gate:** the prototype demonstrates the core task end to end and exposes the important trade-offs well enough for an informed decision. State any fidelity or environment limits.

### 7. Obtain human approval of the visual direction

Present the diagnosis, research takeaways, explored alternatives, chosen prototype, key states, and trade-offs. Ask the human to approve the specific direction and implementation scope or request changes. Approval counts only when it clearly refers to this direction and scope; a general request to improve the product does not pass the gate. If the human requests changes, revise the direction or prototype and present it again.

**Deliver:** the approved prototype or revision, the approval decision, and the agreed scope recorded as the visual baseline.

**Gate:** do not begin broad production implementation until this gate passes. If an existing product's baseline or required capabilities remain unverified, approval covers prototype exploration only; confirm those facts before production implementation. The human may approve the same direction earlier in the active task, but preserve evidence of what was approved.

### 8. Establish a coherent design system and implement

**Do:** translate the approved direction into reusable design roles and components at the level the product needs. Define semantic color and state roles, type hierarchy, spacing and geometry, layout behavior, interaction feedback, and component variants from the approved identity. Use the existing system where it works; introduce shared abstractions when repeated behavior justifies them. Implement complete task flows and states across the approved scope, not just a showcase screen. Keep existing approved baselines intact outside that scope and compare work with the approved prototype as it progresses.

**Deliver:** the implemented experience, the system decisions needed to keep changed surfaces coherent, and a list of any intentional prototype-to-product deviations with reasons.

**Gate:** core flows and states follow the approved direction, shared patterns behave consistently, and no out-of-scope baseline has changed. Return to human approval if a necessary deviation changes the visual direction or scope.

### 9. Validate responsiveness, accessibility, interaction, and regressions

**Do:** run the implemented product and inspect actual renders at representative small, medium, and large viewports for the target platform. Exercise core tasks and relevant empty, loading, error, success, expanded, and disabled states. Check keyboard operation, focus visibility and order, semantic names and roles, contrast, non-color cues, zoom or text resizing, touch targets where applicable, and reduced-motion behavior. Compare changed surfaces to the approved prototype and adjacent surfaces to their approved baseline. Fix defects and repeat the affected checks; do not claim visual validation from source inspection alone.

**Deliver:** rendered captures, task and accessibility findings, regression comparisons, and a clear record of fixes or remaining blockers.

**Gate:** required tasks remain usable at supported viewports; no critical accessibility or interaction defect remains; approved baseline changes are intentional; the actual rendered product matches the approved direction.

### 10. Independently assess visual craft and engineering correctness

Run two distinct reviews. For visual craft, use [the rendered-experience review rubric](references/visual-review-rubric.md) against the approved direction, task scenarios, and captures. Prefer a reviewer who did not implement the change. If one is unavailable, do a cold second pass from the user's perspective without relying on the implementation rationale. For engineering correctness, use the host project's appropriate build, static checks, and tests, and verify that the implemented behavior matches the agreed scope. Never let a passing engineering check substitute for visual review or vice versa.

**Deliver:** separate visual and engineering results, evidence for each finding, unresolved issues, and a final pass or blocked decision.

**Gate:** finish only when the rubric's acceptance bar is met and the relevant engineering checks pass. Report any unavailable check or render as unverified, not passed.

## Completion report

Summarize the chosen mode and scope, key evidence and design decisions, the approved baseline, implementation areas, rendered viewports and states inspected, separate visual and engineering results, and any remaining issue or limitation. Link to artifacts or captures when the environment provides them.
