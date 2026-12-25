---
name: complexity-reduction
description: Assess, plan, or implement capability-preserving reductions in product, software, infrastructure, workflow, or operational complexity. Use when deciding what to remove, consolidate, simplify, replace, defer, or retain.
license: MIT
---

# Complexity Reduction

Eliminate the unnecessary; simplify the essential. Reduce total lifecycle complexity across people, software, operations, and change, not just lines of code, component counts, features, or infrastructure. Preserve the outcomes, safeguards, and flexibility that make the system effective and sustainable.

Use this skill for products, features and portfolios; architectures and codebases; infrastructure and deployments; interfaces and user workflows; dependencies and integrations; configuration and administrative workflows; agent workflows; documentation; and engineering processes. Infer the appropriate mode from the request:

- **ASSESS:** identify causes and recommend justified reductions.
- **PLAN:** define what must remain, sequence changes, and set verification criteria.
- **EXECUTE:** implement authorized reductions and verify their consequences.

Scale inspection and verification to the scope, risk, and reversibility of the change.

## Understand before simplifying

1. **Inspect actual use and dependencies.** Establish what the system does, who or what uses it, why relevant parts exist, and what depends on them. Review actual behavior, architecture, configuration, usage and operational evidence, contracts, constraints, and failure paths. Do not infer that something is unnecessary just because its purpose is unclear or use is not immediately visible.

2. **Classify the complexity.** Distinguish essential domain complexity, necessary technical or operational complexity, accidental complexity, historical residue or obsolete decisions, and speculative complexity for hypothetical needs. Look for duplication, competing implementations, excessive steps, indirect ownership, and costs that move between users, teams, layers, or systems.

3. **Challenge each element's case for existence.** Ask what meaningful outcome it enables, who depends on it, whether its contribution is unique, and whether that value justifies its development, operational, cognitive, financial, and change costs. Identify the resource currently limiting useful progress; account for context switching, coordination, recurring maintenance, and cognitive overhead. Distinguish necessary maintenance from discretionary refinement. When assessing automation, include integration, supervision, failure handling, and ongoing ownership, then check whether it releases more usable capacity than it consumes. Compare existing capabilities and the option to do nothing. Challenge sunk-cost reasoning, historical commitments, premature optimization, unnecessary ownership, and unverified future requirements.

4. **Set preservation boundaries.** Identify the user outcomes, domain behavior, contracts, data, validation, security controls, reliability guarantees, accessibility needs, observability, backups, failure isolation, audit trails, and recovery capabilities that must survive. Distinguish intentional safeguards and justified redundancy from accidental complexity. Keep relevant compatibility, retention, and migration requirements visible.

5. **Choose a proportionate intervention.** Remove obsolete or unjustified elements; consolidate genuinely overlapping capabilities; simplify unnecessary steps, states, dependencies, or abstractions; replace with a suitable existing solution; defer speculative investment; or retain complexity whose value justifies its cost. Prefer removal and consolidation before new abstractions. Accept more local complexity only when it reduces total lifecycle burden or risk. Do not shift complexity elsewhere without improving the overall outcome.

6. **Execute and verify the system-level result.** When authorized, make the smallest coherent change that addresses the cause. Resolve systemic duplication at its shared source and account for dependencies, compatibility, data, migration, staged retirement, and rollback as relevant. Seek consequential approval before irreversible deletion, destructive changes, or material loss of supported capability. Compare representative before-and-after behavior and costs: confirm essential outcomes and safeguards remain, removed elements have no unresolved consumers, and complexity genuinely decreased rather than moved or reappeared elsewhere.

Use evidence suited to the change: runtime observation, dependency and usage analysis, tests, rendered comparisons, operational measures, or maintenance experience. Distinguish verified effects from expected benefits and assumptions. Fewer lines, components, services, dependencies, or features are not proof of improvement. Retain the current system when simplification would add more lifecycle cost or risk than value.

## Deliver proportionate decisions

Provide a proportionate Complexity Reduction Brief: summarize the cause, preservation boundaries, chosen intervention, relevant alternatives, evidence, trade-offs, and verification. Include migration order, regression risks, or remaining justified complexity when they materially affect the decision. Distinguish observed effects from expected benefits and assumptions. Keep routine output concise, and avoid arbitrary reduction targets, unsupported scores, or reporting that does not help decide or verify the change.

Keep responsibilities clear when combining skills. `product-strategy` owns product necessity, timing, maturity, and strategic investment priorities across a portfolio. `economic-capture` owns commercial opportunity cost, economic returns, and allocation toward accessible value capture. `complexity-reduction` owns unnecessary resource consumption, lifecycle burden, and capacity released through simplification. `product-design` defines and validates the human-facing experience. `experience-director` establishes creative identity and experiential craft. `agent-native-engineering` enables secure, dependable programmatic integration and operation. Reuse their evidence and decisions rather than duplicating research, design, or approval work.
