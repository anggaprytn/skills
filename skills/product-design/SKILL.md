---
name: product-design
description: Design, evaluate, refine, or fundamentally reset software-product experiences through rendered audits, research, materially different product directions, purposeful design exploration, proportionate approval, implementation, and independent visual validation. Use for greenfield products, substantial redesigns, and targeted interface refinements.
license: MIT
---

# Product Design & Visual Craftsmanship

Use this skill when product tasks, interaction patterns, information hierarchy, or product outcomes need design work. Work from the product's users, tasks, constraints, and rendered experience rather than a preset aesthetic. Product-design establishes what the experience must do, for whom, and which outcomes and interaction requirements it must meet. When both product definition and open-ended creative expression are in scope, experience-director owns the creative thesis, visual identity, experiential ambition, and expressive interaction craft within the product scope. Either skill remains useful independently.

## Choose a mode and scale the work

- **Greenfield design:** establish the product definition and interaction model. Explore distinct product directions when comparison can resolve meaningful uncertainty. If no product or rendered baseline exists yet, distinguish available evidence from assumptions; do not invent existing capabilities.
- **Fundamental product design reset:** reconsider an inadequate product or interaction direction at its root. Explore alternatives in proportion to the uncertainty and state which capabilities, content, constraints, and proven patterns must survive. If a new visual thesis is also a consequential decision, define the product scope here and direct its creative expression through experience-director.
- **Targeted refinement:** preserve the approved identity and focus on the requested surface. Choose how to explore by the uncertainty, implementation cost, reversibility, risk, and expected rework. Prefer reversible experiments in the actual local application, using representative data, existing components and design tokens, and realistic interaction states, when they provide sufficient confidence at lower total cost. A change's size alone does not justify a standalone prototype or an extra approval cycle. Use a standalone prototype only when it offers a meaningful advantage over local experimentation. Seek approval before consequential or hard-to-reverse changes, or when work crosses the agreed direction or scope. If the work changes the product direction or system-wide structure, treat it as a reset.

Infer the mode and scope when clear. Ask only when the distinction would change the approval boundary or risk to the approved baseline. For an existing product that cannot be inspected or inventoried, mark its baseline and capability claims as provisional and request the missing screens, flows, or capability list before treating a direction as ready for production.

## Working rules

- **Organize interaction around user intent.** Identify the intended outcome before defining screens, actions, navigation, or workflow boundaries, and distinguish it from the system operations needed to achieve it. Challenge flows that make users understand or orchestrate internal architecture, data models, or lifecycle boundaries without helping them decide, act, understand consequences, or recover. When several operations serve one intention, consider a coherent task experience and expose their distinctions only when they materially affect decisions, consequences, permissions, safeguards, or recovery. Keep genuinely different intentions distinct. Name actions and statuses by what users can do and what happens next; explain genuine constraints in task terms rather than leaving internal eligibility labels or disabled dead ends without context or recovery. Check knowable eligibility and prerequisites before requesting confirmation or other user effort; explain actual blockers and their recovery before asking for an action, and recheck at execution when conditions may change. Check each feature, metric, workflow, control, or visible detail against a user or operational need; remove, combine, or relocate it when that better serves the task while preserving required outcomes, domain distinctions, accessibility, safeguards, capability, and context.
- **Preserve meaningful visual structure.** Reduce cognitive effort, not visual elements indiscriminately. Judge hierarchy, grouping, boundaries, contrast, proximity, and alignment by whether they make relationships, states, or affordances easier to recognize; fewer elements alone do not demonstrate improvement. See the [shell and settings reference](references/shell-and-settings.md) for structured and contextual minimalism.
- **Preserve approved directions and scope.** A standalone prototype is an optional exploration aid, not the default visual baseline or implementation specification. When one is used and approved, preserve its design decisions while implementing with the actual application's components and tokens. Seek renewed approval when a change crosses the agreed scope or a consequential or hard-to-reverse boundary.

## Workflow and decision gates

### 1. Understand the product and audit its rendered experience

**Do:** establish the mode, scope, users, primary tasks, content, platform constraints, and success conditions. Map first-time and recurring use and lifecycle states only where they affect a user's decision or continuation. For managed resources, follow relevant paths beyond creation through viewing, editing, association or disassociation, enabling or disabling, archiving or restoring, removal, and failure recovery. Where dependencies block an operation, identify affected resources and a safe, actionable resolution or atomic path where available. For an existing product, run the real interface and inspect important flows across representative routes, shared components, and relevant states. Evaluate routes together as one workspace, keep implementation within scope, and capture a reproducible baseline. For greenfield work without a rendered product, inspect the brief, user evidence, and product artifacts; state what does not yet exist. Use the rendered-experience review rubric for detailed composition and spatial checks.

**Deliver:** a concise product brief, intent-centered task map, scope boundary, captures where available, and observations separated from assumptions.

**Gate:** identify the evidence and unresolved product facts that could change the design. If an existing baseline or capability inventory is unavailable, do not represent assumptions as verified product behavior.

### 2. Research relevant products, systems, and principles

**Do:** inspect a purposeful set of leading products with related users or tasks, relevant established design systems, and established principles for hierarchy, interaction, accessibility, and information clarity. Prefer current primary sources and inspect actual task-relevant screens and states when accessible. Record what a reference does, the problem it addresses, and whether it transfers. Note external source URLs and access dates. Do not copy another product's identity or treat popularity as proof of fit.

**Deliver:** a compact reference brief with observed patterns, applicable principles, limitations, and open questions. If no existing system fits, state that and derive the system from the product's needs.

**Gate:** research tests assumptions from the product audit and gives enough evidence to explore meaningfully different approaches.

### 3. Diagnose root causes

**Do:** trace symptoms to causes across task structure, information architecture, hierarchy, composition, content, interaction, state feedback, responsiveness, accessibility, and system inconsistency. Reproduce important issues in the rendered product and distinguish observations from hypotheses. For copy or information-density audits, use [the information and microcopy reference](references/information-and-microcopy.md). Prioritize by user impact, frequency, task criticality, and risk of misunderstanding. Identify what to remove, change, and preserve; do not use taste alone as a diagnosis.

**Deliver:** a ranked diagnosis with evidence, user impact, likely cause, and design opportunity for each priority issue.

**Gate:** the design opportunities address observed friction while preserving the required capabilities identified in the product brief.

### 4. Define the product experience and identity constraints

**Do:** express the product promise and intended user impression. Define the product-level experience through audience, task structure, information architecture, content, interaction behavior, important states, and success conditions. Preserve existing identity anchors and establish visual constraints needed to support these outcomes; when the creative thesis, visual identity, or expressive interaction is itself a consequential open decision, leave that art-direction decision to experience-director. Validate any direction against product outcomes and task needs.

Design empty, pending, stale, offline, partial, failed, and successful states around established outcomes, meaningful next actions, and recovery. Keep status claims accurate and preserve useful context. For detailed copy and state-message decisions, use [the information and microcopy reference](references/information-and-microcopy.md). For navigation shells and settings, read the [shell and settings reference](references/shell-and-settings.md). Use the rendered-experience review rubric for detailed composition checks. Evaluate visual emphasis, surface treatments, and motion against intended product outcomes and identity; keep them when they communicate meaning or feeling without compromising clarity, access, or task success. Respect reduced-motion preferences. For refinements, preserve relevant identity anchors; for resets, state what is being replaced and what must survive.

**Deliver:** a direction statement, design principles, preservation boundaries, and important trade-offs.

**Gate:** the direction fits the product and each principle guides a visible decision.

### 5. Develop distinct product directions

For greenfield design and fundamental resets, explore materially different product approaches when comparison will improve the decision. Meaningful differences can come from task flow, navigation, information hierarchy, or interaction model; a visual treatment change on the same product structure is not a second product direction. Keep the same product brief, task, and constraints across alternatives. Do not force a concept count when evidence supports one direction. For targeted refinements, use only as many alternatives as help resolve the actual decision.

For each explored direction, state its central idea, task flow, hierarchy, product fit, likely strengths, weaknesses, implementation implications, and unresolved risks.

**Deliver:** when alternatives are needed, direction briefs with enough layout and behavior detail to compare through local application experiments or standalone prototypes, as appropriate.

**Gate:** both required directions offer genuinely different, plausible answers to the diagnosed product problem.

### 6. Explore and render directions

**Do:** choose the exploration method by the uncertainty, implementation cost, reversibility, risk, and expected rework. When the product runs locally, prefer experiments in the actual application with representative data, real components and design tokens, and realistic interaction states if they provide sufficient confidence at lower total cost. Reversible local experimentation does not itself require a separate prototype or approval cycle. Use standalone prototypes only when they materially improve comparison of uncertain directions, reduce expected rework or risk, or are meaningfully cheaper or safer than changing the local application; the size of a change alone is not a reason. For greenfield work without a runnable product, use a renderable prototype or another suitable way to compare directions.

Use the same representative data, tasks, viewport sizes, supported themes, and common interaction states across directions. Add direction-specific states only when an interaction model requires them, and label them separately. Include states that affect the decision, such as populated, empty, loading, error, partial, uncertain, and completion states where relevant. Keep evidence comparable so polish does not bias the comparison. Exercise complete critical sequences from intent through established outcome and return to productive work. Include first-use and repeat-use paths plus relevant lifecycle variations from the task map; check that users do not repeat setup, navigation, or administrative steps without a task-specific reason. Inspect for flicker, layout shifts, remounts, focus loss, misleading transient states, stale actions, and disruptive changes to unaffected elements. Check that navigation and asynchronous updates preserve useful scroll, selection, focus, and input context, and that temporary states reconcile after completion. Use recordings or frame-level inspection for temporal behaviors. After any edit to a candidate, re-render the affected matched states and viewports and rerun affected task checks; never compare captures from different revisions.

Render candidate directions in the actual application or selected prototype and capture screens or recordings under matched conditions. Provide runnable or clickable access when available. Wireframes and textual descriptions may explain the evidence but cannot replace rendered evidence when visual comparison is needed. If the actual application and candidates cannot be rendered, report the specific limit and keep visual claims unverified.

**Deliver:** the matched scenarios and conditions, rendered visual evidence, task findings, and any fidelity or environment limits; include standalone prototypes only when they were the chosen exploration method.

**Gate:** when the mode calls for multiple directions, each has current visual evidence and task results for the required common states and viewports. Every comparison capture reflects current candidate revisions. Any missing rerun is unverified and blocks a recommendation or approval that depends on it.

### 7. Compare and recommend

**Do:** critically compare strengths, weaknesses, product fit, task outcomes, visual craft, interaction continuity, spatial stability, responsive and accessible behavior, implementation implications, and trade-offs. Use observed outcomes and matched rendered evidence. If measurable user-task data is available, report its method and conditions. Do not invent numeric aesthetic scores or let a score replace findings.

When alternatives were explored, recommend the stronger direction by name and explain why it best fits the product and acceptance criteria. State what it gives up and what remains uncertain. A balanced comparison is required even when one is the clear recommendation. When the task needs only one focused refinement, state whether the rendered result meets the criteria and identify remaining uncertainty.

**Deliver:** an evidence-backed comparison and a clear recommendation when alternatives were explored, or a focused refinement disposition and remaining uncertainty.

**Gate:** when the work crosses an approval boundary, the human has enough visual and task evidence to decide; otherwise, the rendered evidence establishes whether the authorized refinement meets its criteria.

### 8. Obtain approval at consequential decision boundaries

Seek approval before committing a consequential or hard-to-reverse change, replacing an established product direction or approved visual identity, or crossing the agreed scope. When approval is required, present current rendered evidence from the chosen exploration method, critical interactions and states, the comparison when alternatives were explored, and a recommendation. Ask the human to select a direction, request a hybrid, reject the options, or request iteration only when that decision is part of the approval boundary. When the user has authorized the direction and scope, take ownership of remaining design decisions and continue without adding an approval stage. Reversible experimentation within the authorized scope, including local changes in the actual application, does not require a separate prototype approval cycle.

- **Selection:** record the chosen direction and implementation scope.
- **Hybridization:** state which elements come from each direction, resolve conflicts into one coherent system, render the hybrid under the same conditions, and seek approval for that direction when required.
- **Rejection:** return to the diagnosis or product direction and explore the smallest set of new alternatives needed to resolve the issue. Do not commit consequential implementation before approval.
- **Iteration:** update the requested direction or implementation, rerun affected scenarios and render checks, then seek approval for the revision when required.

Approval must identify the direction and scope; it need not identify a standalone artifact. If an existing product's baseline or required capabilities are still unverified, approval covers the explored direction and stated assumptions; verify those facts before making commitments that depend on them.

**Deliver:** the approved direction and scope where approval is required, with the rendered evidence that informed the decision.

**Gate:** do not commit consequential or hard-to-reverse implementation, or broaden beyond the agreed scope, until the human approves a specific direction and scope. Continue reversible, in-scope refinements through the actual application without an extra approval gate.

### 9. Establish a coherent system and implement

**Do:** implement the chosen direction in the actual product with reusable design roles and components at the level the product needs. When local experimentation already uses production components and tokens, continue from that implementation. Avoid parallel copies of production components in standalone prototypes when actual components can be used; do not translate a prototype's separate component structure into production when direct implementation is more efficient. Define semantic color and state roles, type hierarchy, spacing and geometry, shared container and layout constraints, layout behavior, feedback, and component variants from the approved identity. Let related components inherit dimensions and alignment from those constraints so repeated gutters, columns, and surface edges stay coherent; avoid unrelated per-component values that create drift. Consolidate competing tokens and styling rules that serve equivalent purposes, and correct unexplained drift at the shared source instead of patching individual screens. Compare equivalent components in their actual route and state contexts; preserve variations justified by content, task, or emphasis rather than forcing identical dimensions. Remove unnecessary borders, arbitrary one-off fixed spacing, and redundant treatments where this preserves clarity and capability. Use existing systems that fit; add shared abstractions when repeated behavior justifies them. Implement complete flows and states across the approved scope, not only a showcase screen. Preserve useful scroll, selection, focus, and input context during navigation and localized updates; persist justified preferences and avoid refreshing unaffected content. Preserve approved baselines outside scope.

**Deliver:** the implemented experience, necessary system decisions, and material deviations from approved direction or criteria.

**Gate:** implementation follows the approved direction or agreed criteria and preserves unrelated baselines. Return to approval if a necessary change alters the direction or scope.

### 10. Validate the actual rendered product

Run the actual application and inspect the final implemented experience at representative supported viewport sizes, themes, and states, including light and dark appearances where supported and empty, typical, high-volume, loading, and failure states where relevant. Compare the approved direction or criteria with implementation across representative routes, shared components, and core tasks under matched conditions; view complete captures together to judge the workspace as a whole. Exercise critical workflows through outcome, closure, and the next usable state. Inspect rendered states and interaction sequences for hierarchy, spatial stability, accurate feedback, reconciled controls and data, preserved user context, accessible use, recovery, and adjacent-flow regressions. Use the [rendered-experience review rubric](references/visual-review-rubric.md) for detailed visual checks and the [information and microcopy reference](references/information-and-microcopy.md) when copy or information density affects the task. When shared components or patterns change, trace mismatches to their source and recheck affected routes and flows. Fix defects and repeat affected checks. Source inspection alone does not establish visual correctness.

**Deliver:** rendered captures, task outcomes, accessibility and interaction findings, baseline comparisons, and remaining blockers.

**Gate:** core tasks and supported states work; the actual product matches the approved direction; no unresolved blocker or unapproved baseline change remains.

### 11. Independently assess visual craft and engineering correctness

Run separate reviews. For visual craft, use [the rendered-experience review rubric](references/visual-review-rubric.md) against the approved direction or criteria, task outcomes, and matched renders. Prefer a reviewer who did not implement the work. If unavailable, conduct a cold second pass from the user's perspective. Record evidence and findings rather than assigning unsupported quality scores. For engineering correctness, use the host project's relevant build, static checks, and tests. Do not let either review stand in for the other.

**Deliver:** distinct agent-verified visual and engineering results with evidence, unresolved issues, and clear meets-criteria, revision-required, or unverified dispositions. Record final human acceptance separately as accepted, pending, or not requested.

**Gate:** agent review and automated checks establish verification, not human acceptance. Any approval of a direction or prototype does not approve the implemented rendering. For greenfield work, resets, or material refinements where final acceptance is in scope, mark it accepted only after the human explicitly approves the actual rendered product; if unavailable, report agent-verified with acceptance pending. Do not claim visual acceptance for authenticated deployed states that were not inspected; mark those states unverified and identify the render or access limit. Do not add a sign-off request for a low-risk refinement whose agreed scope does not require one. Report unavailable renders or checks as unverified.

## Completion report

Summarize only what the selected mode required. For greenfield work and resets, report the alternatives, comparison, human decision, approved baseline, implementation, and separate visual and engineering results as applicable. For targeted refinements, report scope, material changes, rendered or task evidence, relevant checks, and unresolved limits without inventing absent stages. Link to runnable artifacts and captures when available.
