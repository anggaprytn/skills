# Information necessity and microcopy

Use this reference for a requested copy audit or when wording, labels, or information density materially affect a product task. Fold only the relevant checks into the existing product-design workflow; this is not another workflow stage. Adapt the depth to the requested scope and preserve effective copy and justified product-specific variation.

## Decide what earns space

Judge each visible message, label, description, status, value, and supporting detail in its rendered context. Ask whether it helps the user complete a task, make a decision, understand a meaningful distinction, or act with appropriate confidence. When it serves none of these purposes, remove it. Prefer removal over shortening when the information itself adds no value. When the information is needed, retain it and make its meaning easier to grasp rather than optimizing for brevity alone.

Look for content that repeats a heading, field label, control name, nearby explanation, or obvious surrounding context. Do not keep a description just because it is short, or remove one just because it repeats product terminology: establish whether it contributes meaning for this user, at this point in the task, in the relevant state. Preserve distinctions that affect choices or outcomes.

Use hierarchy and familiar controls to carry meaning that is already clear. Put secondary explanation near the decision or action it informs, or reveal it on demand when the user needs it. Prefer contextual messaging for conditions that occur only in a particular state over permanent helper text. Progressive disclosure must remain discoverable and accessible; keep essential instructions, consequences, and recovery guidance available at the point they matter.

Before recommending a change, inspect the surrounding interface and the relevant task flow, interaction states, business rules, roles or permissions, and source of truth. Source strings help locate reuse and patterns, but an isolated string does not establish what users see or what the message must convey.

## Write clear, consistent product language

Use natural language that fits the audience, product, language, and platform. Prefer familiar terms and concrete actions; retain domain terms when users need them to understand the work or communicate accurately. Use sentence case for interface text unless the language, product identity, or platform convention calls for another form. Keep terms consistent when they refer to the same concept, and preserve different terms when the underlying domain distinction is real.

Make labels, actions, explanations, and feedback agree with each other and with the actual outcome. Do not rely on shorter wording to fix an unclear decision, control, or hierarchy. Format dates, quantities, measurements, monetary values, and statuses for their context, preserving precision when it affects the task. Account for localization, plural rules, variable content, reading order, and text expansion in the rendered product.

## Describe system state accurately

Use the product's real operation and data model to distinguish states that have different consequences. Depending on the product, users may need to distinguish work that is starting, still in progress, locally saved, queued, confirmed by a remote service, synchronized across devices, stale, partially complete, failed, or in conflict. Do not imply that a request is complete because it was accepted, that local changes are synchronized, or that content is unavailable when it is merely stale or offline.

For asynchronous work, acknowledge the action promptly when useful, then report progress or completion only as accurately as the system can establish. For offline-first behavior, explain what is available locally and what still awaits a connection when that affects the user's next action. Show freshness, last confirmed state, affected work, or conflict details when they help the user decide what to do. Avoid fabricated progress, unsupported promises, and routine success messages that add no useful confirmation.

For errors and recovery, explain the actual problem and its effect in terms users can act on. State whether work was preserved, changed, or left pending only when verified. Offer a relevant next step when one exists, and preserve user input through recoverable failures. Keep sensitive diagnostic details out of user-facing messages while providing enough information for a safe decision and recovery.

## Review the surface and find shared causes

For a targeted review, follow the requested message or element into the rendered screen, inspect the surrounding content and controls, and exercise the states that change its meaning. For a comprehensive repository-wide audit, inventory likely user-facing copy and shared definitions across web and mobile surfaces, localization resources, shared components, and API-to-interface message mappings, then inspect representative contexts and track areas that could not be reviewed. Inspect the actual rendered experience at relevant viewport sizes and states; source searches alone cannot verify hierarchy, repetition, truncation, timing, accessibility, or the message a user receives.

Inspect localization resources in context and validate translated strings in their actual layout where available. Check user-facing API messages at the point they are mapped, transformed, or shown; an API error or developer diagnostic is in scope only when it reaches users. Trace repeated findings to shared components, canonical strings, message mappings, or domain rules. When implementation is authorized, correct a systemic cause at its shared source if the contexts truly share meaning; retain separate variants when their task or consequences differ.

Classify findings where useful:

- **KEEP** — the information contributes necessary meaning or supports the task as rendered.
- **REMOVE** — it adds no meaningful task, decision, or comprehension value, or merely repeats nearby context.
- **SHORTEN** — it is needed, and the same meaning can be understood faster with less wording.
- **REWRITE** — it is inaccurate, ambiguous, unnatural, inconsistent, or mismatched to the actual state or action.
- **MERGE** — multiple fragments repeat a shared point and can be combined without obscuring distinct meanings.
- **MOVE** — it belongs nearer to the relevant action, decision, or state, or can be disclosed contextually.
- **CONDITIONAL** — it is useful only for a stated role, state, risk, or task; make that condition and its presentation clear.

Prioritize qualitatively by user impact, frequency, task criticality, and the risk of misunderstanding. Trace material findings to a rendered route, component, locale, state, or user-facing API path, and include source references when available. Link or identify a screenshot or recording of the relevant rendered state when available; describe render limits when evidence is missing. Mark claims as verified, context-dependent, or unreviewed. Identify the shared cause and practical change when evidence supports them. Avoid mandatory scores, word limits, finding quotas, and exhaustive reports that make the review harder to use.

## Preserve essential guidance

Do not remove information required for accessibility, informed consent, security or privacy, compliance, meaningful operational consequences, or recovery. Preserve accessible names, instructions, and status communication even when visible copy changes; check keyboard and assistive-technology access, reading order, focus, and non-color cues in the actual interface. Keep material consequences of destructive or irreversible actions, permissions, data handling, and user commitments clear at the point of choice. Retain recovery steps needed to restore work, resolve conflicts, retry safely, or understand what happened. If necessity depends on an unclear domain, legal, or operational rule, treat removal as context-dependent until that rule is verified.
