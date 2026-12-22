---
name: product-design
description: Design, evaluate, refine, or fundamentally reset software-product experiences through rendered audits, research, materially different creative directions, interactive prototyping, human approval, implementation, and independent visual validation. Use for greenfield products, substantial redesigns, and targeted interface refinements.
license: MIT
---

# Product Design & Visual Craftsmanship

Use this skill when product tasks, interaction patterns, information hierarchy, or visual identity need design work. Work from the product's users, tasks, constraints, and rendered experience rather than a preset aesthetic. Choose methods that fit the host product; do not assume a particular technology, platform, design system, or visual style.

## Choose a mode and scale the work

- **Greenfield design:** establish a product identity and interaction model. Run the full two-direction exploration and approval workflow. If no product or rendered baseline exists yet, distinguish available evidence from assumptions; do not invent existing capabilities.
- **Fundamental product design reset:** reconsider an inadequate visual or interaction direction at its root. Run the full two-direction workflow and state which capabilities, content, constraints, and proven patterns must survive.
- **Targeted refinement:** preserve the approved identity and focus on the requested surface. For a low-risk local change that does not alter identity, information hierarchy, a task flow, or shared patterns, implement within the baseline and verify the actual render without forcing multiple prototypes or an extra approval stage. For a material refinement, use a focused prototype and approval proportional to its impact. If the work changes the product's creative direction or system-wide structure, treat it as a reset.

Infer the mode and scope when clear. Ask only when the distinction would change the approval boundary or risk to the approved baseline. For an existing product that cannot be inspected or inventoried, mark its baseline and capability claims as provisional and request the missing screens, flows, or capability list before treating a direction as ready for production.

## Working rules

- **Design before implementation. Explore before committing.** For greenfield work and resets, build and compare two high-fidelity directions before broad production changes.
- **Compare evidence under equivalent conditions.** Use the same representative task, content or data, viewport sizes, themes, and comparable interaction states for both directions. Use screenshots for static composition and recordings or frame-level inspection for temporal behavior; text and wireframes alone cannot pass the comparison gate.
- **Make the product coherent as a whole.** Align navigation, information, components, feedback, and states across the approved scope. Do not use a local redesign as permission to restyle unrelated surfaces.
- **Reduce cognitive load while preserving capability.** Clarify hierarchy, group related information, remove competing detail, and reveal more when useful. Keep important actions and advanced capability findable and usable.
- **Keep claims traceable.** Separate observed evidence, measurable task results, and hypotheses. Tie proposed changes to user needs, research, and the agreed acceptance criteria.
- **Preserve approved baselines.** Treat the approved prototype as the visual acceptance baseline. If production work reveals a direction change, return for approval before broadening implementation.
- **Review visual craft separately from engineering correctness.** A passing build cannot prove visual quality, and a convincing render cannot prove correct behavior.

## Workflow and decision gates

### 1. Understand the product and audit its rendered experience

**Do:** establish the mode, scope, users, primary tasks, content, platform constraints, and success conditions. For an existing product, run the real interface and inspect important flows across representative routes, recurring components, and relevant empty, loading, populated, error, and success states. Evaluate the routes together as one workspace rather than as independently optimized pages, while keeping implementation within the agreed scope. Inspect hierarchy, density, content widths, responsive gutters, navigation landmarks, primary and secondary control placement, scroll and overflow boundaries, responsive behavior, and spatial continuity across expanded, collapsed, and responsive shell states. Notice whether whitespace is purposeful or left over from arbitrary widths or imbalance. Capture a reproducible baseline. For greenfield work without a rendered product, inspect the actual brief, user evidence, and product artifacts; state what does not yet exist.

**Deliver:** a concise product brief, task map, scope boundary, captures where available, and observations separated from assumptions.

**Gate:** identify the evidence and unresolved product facts that could change the design. If an existing baseline or capability inventory is unavailable, do not represent assumptions as verified product behavior.

### 2. Research relevant products, systems, and principles

**Do:** inspect a purposeful set of leading products with related users or tasks, relevant established design systems, and established principles for hierarchy, interaction, accessibility, and information clarity. Prefer current primary sources and inspect actual task-relevant screens and states when accessible. Record what a reference does, the problem it addresses, and whether it transfers. Note external source URLs and access dates. Do not copy another product's identity or treat popularity as proof of fit.

**Deliver:** a compact reference brief with observed patterns, applicable principles, limitations, and open questions. If no existing system fits, state that and derive the system from the product's needs.

**Gate:** research tests assumptions from the product audit and gives enough evidence to explore meaningfully different approaches.

### 3. Diagnose root causes

**Do:** trace symptoms to causes across task structure, information architecture, hierarchy, composition, content, interaction, state feedback, responsiveness, accessibility, and system inconsistency. Reproduce important issues in the rendered product and distinguish evidence from hypotheses. Prioritize by user impact, frequency, and confidence. Identify what to remove, change, and preserve; do not use taste alone as a diagnosis.

**Deliver:** a ranked diagnosis with evidence, user impact, likely cause, and design opportunity for each priority issue.

**Gate:** the design opportunities address observed friction while preserving the required capabilities identified in the product brief.

### 4. Set creative direction and product identity

**Do:** express the product promise and intended user impression. Set concise, natural, consistent interface language and context-appropriate capitalization from the product identity, language, and platform conventions across labels, headings, actions, and feedback. Use minimum sufficient copy: omit descriptions, subtitles, helper text, or labels that merely restate obvious functionality; let hierarchy, composition, familiar controls, and interaction carry evident purpose, and reveal supplementary explanation contextually. Preserve wording needed for comprehension, accessibility, informed decisions, security, and error recovery; optimize for understanding rather than word count. Present timestamps, durations, quantities, file sizes, monetary values, percentages, and statuses in readable, context-appropriate formats; preserve exact values where precision matters, and keep terminology and formatting consistent across related surfaces. Prefer meaningful human-readable interpretations to raw technical representations when those serve the task better. Define readable typographic roles and hierarchy, component geometry and padding, optical alignment and balance, spatial rhythm, section composition, and intentional spacing around headings, separators, disclosures, controls, and content groups. Compose content widths, responsive gutters, negative space, and visual weight around the task and content state. Choose centered, full-width, or split composition according to the task and content; whitespace should focus, separate, or orient content, not merely absorb leftover width or mask imbalance. Treat empty, loading, pending, populated, stale, failed, offline, and successful states as deliberate designs. Give empty states a useful next action; keep content and layout stable during asynchronous work where appropriate, give immediate accurate feedback, preserve input through recoverable failures, and make recovery clear. For navigation and shell surfaces, including sidebars, headers, toolbars, navigation rails, and inspectors, define relational rules for icon geometry and stroke, optical alignment, spacing, hit areas, vertical rhythm, and predictable placement of primary and secondary controls. Relate shell, navigation, header, toolbar, content, and contextual panels as one spatial system. Prioritize frequent actions and progressively disclose secondary ones through contextual menus, hover or focus actions, selection-aware controls, and inline editing where they fit the task. Keep these capabilities discoverable with accessible keyboard and touch equivalents; prefer a safe undo to a confirmation dialog, and consider shortcuts or command interfaces when they improve repeated work. Preserve orientation and user context across expanded, collapsed, responsive, and navigation states; retain useful scroll position, selection, focus, and input across updates when appropriate, and prefer localized updates over refreshing unaffected content. Persist user preferences when doing so supports a repeated task. A control may reuse an existing landmark, such as a logo area revealing a sidebar toggle, only when its purpose remains discoverable on hover and keyboard focus, with an accessible name and usable hit area. Place popovers relative to their trigger and available viewport, handling collisions and responsive changes. Keep scroll regions, overflow, clipping, and scrollbar behavior predictable; preserve content and keep account or workspace controls stable where that helps the task.

When settings belong in the product, design them as a task-oriented workspace: group by meaningful user goals, add search when scale or discovery warrants it, keep setting-row geometry consistent and labels clearly associated with controls, support contextual editing and progressive disclosure, and make return paths predictable. Avoid fragmenting a task across forms or cards, repeating descriptions, or keeping settings without an established need. Where users can act on meaningful system state, consider compact ambient indicators for health, resource use, or activity. Base them on verified runtime data, make stale or unavailable values clear, and reveal detail contextually so it does not permanently consume workspace. Preserve accessible names and non-color cues, and keep indicators relevant and well placed across viewports and interaction states.

Use borders, shadows, gradients, and masks only where they improve legibility, hierarchy, or surface continuity. Use smooth, restrained transitions to preserve spatial orientation and respect reduced motion. Adapt these choices to the product's purpose and information architecture; none is a universal shell template. State which visual relationships equivalent elements should share and which task, content, or hierarchy differences justify variation; consistency does not require identical dimensions. Make the approved direction reproducible with concrete values, token roles, or relationships where implementation needs them. Derive these from the product; do not impose a universal scale, palette, font, component style, or trend. For refinement, identify the identity anchors to preserve. For a reset, name the direction being replaced and what must remain.

**Deliver:** a direction statement, design principles, preservation boundaries, and important trade-offs.

**Gate:** the direction fits the product and each principle guides a visible decision.

### 5. Develop distinct creative directions

For greenfield design and fundamental resets, develop **Direction A** and **Direction B** before selecting a direction. They must differ in a meaningful strategy such as composition, navigation, information hierarchy, density, or interaction model. A color, typeface, or decorative treatment change on the same structure is not a second direction. Keep the same product brief, task, and constraints for both.

For each direction, state its central idea, task flow, hierarchy, product fit, likely strengths, weaknesses, implementation implications, and unresolved risks. For targeted refinement, use only as many directions as help resolve the actual decision.

**Deliver:** named direction briefs with enough layout and behavior detail to build comparable prototypes.

**Gate:** both required directions offer genuinely different, plausible answers to the diagnosed product problem.

### 6. Prototype and render both directions

**Do:** build high-fidelity prototypes of Direction A and Direction B; make them interactive when the environment allows. Use the same representative data, tasks, viewport sizes, supported themes, and common interaction states in both. Add direction-specific states only when an interaction model requires them, and label them separately. Include the states that affect the decision, such as populated, empty, loading, error, and completion states where relevant. Keep fidelity comparable so polish does not bias the comparison. Exercise complete critical sequences and inspect for flicker, layout shifts, remounts, focus loss, misleading transient states, and disruptive changes to unaffected elements. Check that navigation and asynchronous updates preserve useful scroll, selection, focus, and input context. Use recordings or frame-level inspection for temporal behaviors. After any edit to either prototype, re-render both directions for the affected matched states and viewports and rerun affected task checks; never compare captures from different prototype revisions.

Render both directions and capture actual screens or recordings under the matched conditions. Provide runnable or clickable access when available. Wireframes and textual descriptions may explain the evidence but cannot replace it. If rendering or prototyping is unavailable, report the specific limit and keep the visual comparison and approval gate blocked.

**Deliver:** both prototypes, the matched scenarios and conditions, rendered visual evidence, task findings, and any fidelity or environment limits.

**Gate:** every comparison capture reflects the current prototype revisions, and both directions have current visual evidence and task results for the required common states and viewports. Any missing rerun is unverified and blocks recommendation and approval.

### 7. Compare and recommend

**Do:** critically compare strengths, weaknesses, product fit, task outcomes, visual craft, interaction continuity, spatial stability, responsive and accessible behavior, implementation implications, and trade-offs. Use observed outcomes and matched rendered evidence. If measurable user-task data is available, report its method and conditions. Do not invent numeric aesthetic scores or let a score replace findings.

Recommend the stronger direction by name and explain why it best fits the product and acceptance criteria. State what it gives up and what remains uncertain. A balanced comparison is required even when one direction is the clear recommendation.

**Deliver:** an evidence-backed comparison and a clear recommendation for Direction A or Direction B.

**Gate:** the human has enough visual and task evidence to make a decision about the specific alternatives and their trade-offs.

### 8. Obtain human approval

Present both rendered directions, their critical interactions and states, the comparison, and the recommendation. Ask the human to select A or B, request a hybrid, reject both, or request iteration. A general request to improve the product is not approval of a specific visual baseline.

- **Selection:** record the chosen direction and implementation scope.
- **Hybridization:** state which elements come from each direction, resolve conflicts into one coherent system, render the hybrid under the same conditions, and seek approval for that prototype.
- **Rejection:** return to the diagnosis or creative direction and present a new materially different pair. Do not begin broad implementation.
- **Iteration:** update the requested direction, rerun affected scenarios and render checks, then seek approval for the revised baseline.

Approval must identify the actual prototype and scope. If an existing product's baseline or required capabilities are still unverified, approval covers prototype exploration only; confirm those facts before production implementation.

**Deliver:** the explicitly approved prototype and scope, recorded as the visual acceptance baseline.

**Gate:** do not begin broad production implementation until the human approves a specific direction and scope.

### 9. Establish a coherent system and implement

**Do:** translate the approved direction into reusable design roles and components at the level the product needs, with enough detail to reproduce it. Define semantic color and state roles, type hierarchy, spacing and geometry, layout behavior, feedback, and component variants from the approved identity. Consolidate competing tokens and styling rules that serve equivalent purposes, and correct unexplained drift at the shared source instead of patching individual screens. Compare equivalent components in their actual route and state contexts; preserve variations justified by content, task, or emphasis rather than forcing identical dimensions. Remove unnecessary borders, arbitrary one-off fixed spacing, and redundant treatments where this preserves clarity and capability. Use existing systems that fit; add shared abstractions when repeated behavior justifies them. Implement complete flows and states across the approved scope, not only a showcase screen. Preserve useful scroll, selection, focus, and input context during navigation and localized updates; persist justified preferences and avoid refreshing unaffected content. Preserve approved baselines outside scope.

**Deliver:** the implemented experience, necessary system decisions, and reasons for any prototype-to-product deviations.

**Gate:** implementation follows the approved prototype and preserves unrelated baselines. Return to approval if a necessary change alters the direction or scope.

### 10. Validate the actual rendered product

Run the product and inspect actual renders at representative supported viewport sizes, themes, and states. Compare the approved baseline and implementation across representative routes, shared component instances, and meaningful variants, using matched tasks, content, viewport, theme, and state; view the captures together to judge the workspace as a whole. Compare static composition with screenshots captured under equivalent conditions. For navigation and shell surfaces, render and compare expanded, collapsed, hover, keyboard-focus, active, menu-open, and responsive states where supported; include empty, loading, pending, populated, stale, failed, offline, and successful states when they affect composition. Check icon alignment and geometry, stable landmarks and control placement, content widths and negative space, popover alignment and collision handling, scroll and overflow behavior, and that collapsed controls remain usable with accessible labels, tooltips where helpful, keyboard navigation, and visible focus. For settings, inspect category and search usefulness, row and label-control alignment, contextual edits, and return behavior. For operational indicators, compare displayed values and freshness with runtime sources and inspect their disclosure, accessible status cues, and placement across relevant states and viewports. Exercise complete workflows to verify that navigation and updates preserve relevant scroll, selection, focus, and user input; observe whether updates stay localized and whether feedback and recovery actions are timely and accurate. Check dates, quantities, monetary values, percentages, and statuses for readable formatting and appropriate precision across related surfaces. Record interaction sequences or inspect frames to find flicker, layout shifts, remounts, focus loss, unexpected scrolling, misleading states, and disruption to unaffected elements. Check that geometry remains stable across related views, navigation, and asynchronous changes, allowing only intentional transitions. When a shared component or interaction pattern changes, trace mismatches to their shared source and recheck affected routes, instances, and flows. Also check keyboard use, focus order and visibility, semantics, contrast, non-color cues, zoom or text resizing, touch targets where relevant, reduced motion, and adjacent-flow regressions. Fix defects and repeat affected checks. Component conformance or source inspection alone does not establish visual correctness.

**Deliver:** rendered captures, task outcomes, accessibility and interaction findings, baseline comparisons, and remaining blockers.

**Gate:** core tasks and supported states work; the actual product matches the approved direction; no unresolved blocker or unapproved baseline change remains.

### 11. Independently assess visual craft and engineering correctness

Run separate reviews. For visual craft, use [the rendered-experience review rubric](references/visual-review-rubric.md) against the approved baseline, task outcomes, and matched renders. Prefer a reviewer who did not implement the work. If unavailable, conduct a cold second pass from the user's perspective. Record evidence and findings rather than assigning unsupported quality scores. For engineering correctness, use the host project's relevant build, static checks, and tests. Do not let either review stand in for the other.

**Deliver:** distinct agent-verified visual and engineering results with evidence, unresolved issues, and clear meets-criteria, revision-required, or unverified dispositions. Record final human acceptance separately as accepted, pending, or not requested.

**Gate:** agent review and automated checks establish verification, not human acceptance. The prototype approval earlier in the workflow approves a design baseline, not the implemented rendering. For greenfield work, resets, or material refinements where final acceptance is in scope, mark it accepted only after the human explicitly approves the actual rendered product; if unavailable, report agent-verified with acceptance pending. Do not add a sign-off request for a low-risk refinement whose agreed scope does not require one. Report unavailable renders or checks as unverified.

## Completion report

Summarize mode and scope, product evidence and research, the diagnosis, Direction A and B, matched rendered evidence, comparison and recommendation, the human decision, approved visual baseline, implementation, and separate visual and engineering results. Link to prototypes and captures when available.
