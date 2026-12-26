---
name: capability-architecture
description: Proactively discover and compose internal and external capabilities into a coherent, evolving architecture across workflows, applications, infrastructure, and providers. Use for opportunity and gap discovery, dependency mapping, integration boundaries, ecosystem composition, and incremental evolution; use product-strategy for product necessity, positioning, or investment.
license: MIT
---

# Capability Architecture

Design a coherent system of capabilities around the outcomes it must support. Apply to an application, workflow, connected services, product portfolio, organization, or broader technology ecosystem. Find where existing capabilities can reinforce one another, what is missing, and how the system can evolve without adding unjustified coupling or lifecycle burden. Architectural coherence is a design property; it does not prove operational or economic value.

Use this skill when the main question is how capabilities should fit together, where the system is constrained, or which internal and external capabilities could improve it. Default to authorized inspection, current research, and recommendations. A recommendation does not authorize implementation, procurement, spending, or external changes.

## Establish purpose and system boundary

Start with the operator's objectives, beneficiaries, existing workflows, constraints, strategic direction, and intended outcomes. Cover current operational needs and credible future requirements. Bound the system being assessed and identify relevant people, services, products, data, infrastructure, suppliers, and policies. If context is incomplete, proceed with clear assumptions unless a missing fact would change the architecture materially.

Keep outcomes and capabilities distinct from the components used to provide them. A capability may span people, process, information, software, infrastructure, and external services. Do not let the available technology define the need, or assume every product or workflow should join one ecosystem.

## Discover and map what exists

Inspect authorized repositories, documentation, deployed services, infrastructure, interfaces, integrations, data flows, configuration, and evidence of actual use. Use the sources that can confirm the claims relevant to the decision; do not turn discovery into an exhaustive inventory by default.

When prior capability maps, architecture decisions, integration records, or assessment findings are available, reuse them as a provisional baseline. Check for material changes and verify freshness where it could affect the decision; focus renewed inspection on affected capabilities, dependencies, and opportunities instead of repeating settled discovery. Distinguish inherited assumptions from newly verified findings. When explicitly requested, preserve or update useful architectural knowledge in existing authorized documentation or knowledge systems.

For each material capability, record its purpose, owner or operator, consumers, implementation, interfaces, data and authority boundaries, dependencies, and observed usage. Mark its evidence state clearly:

- **Implemented:** a relevant implementation or configuration exists.
- **Operational:** it works under the intended conditions, based on observed evidence.
- **Integrated:** an end-to-end connection or workflow is confirmed to work across the relevant boundary.
- **Planned:** it is proposed or scheduled but not yet delivered.
- **Unverified:** evidence is insufficient to confirm the claim.

These states can coexist; do not collapse them into a single maturity label. Documentation, a dependency, endpoint, or configuration entry does not by itself prove that a capability is operational, integrated, or used. Separate direct observations from reported claims and inferred relationships.

Map the useful path from outcomes through workflows and capabilities to the components or providers that supply them. Trace material dependencies, capability ownership, sources of truth, contracts, shared primitives, information flows, trust boundaries, and failure paths. Check where responsibilities overlap, a binding constraint or manual handoff blocks an end-to-end workflow, components are isolated despite useful complementarity, or a shared dependency creates hidden coupling. Use a diagram when it clarifies important relationships or alternatives.

## Find gaps and composition opportunities

Follow important workflows end to end. Look for missing capabilities, bottlenecks, fragmented work, duplicated implementations, poorly aligned components, underused assets, and interfaces that force avoidable coordination. Also reason from owned, accessible, and potentially external capabilities toward previously unrecognized outcomes, useful combinations, emerging workflows, and strategic options that current plans may not name. Investigate what complementarity makes possible, including outcomes beyond existing workflows. Proactively ask what existing capabilities could do together that none delivers alone, and whether an external capability could materially extend the system. Do not treat connectivity, consolidation, or a larger platform as goals in themselves.

For each meaningful opportunity, explain the outcome it could unlock, the mechanism of complementarity, the dependencies it introduces, and the evidence that would show the composition works. Distinguish credible opportunities from speculative possibilities using evidence of need, enabling conditions, fit, and lifecycle cost. Keep speculative ideas as hypotheses or options; recommend implementation only when the outcome and composition are sufficiently justified. Distinguish verified facts, inferred relationships, hypotheses, proposed capabilities, and unknowns. Prefer a manual or no-change option when automation or integration would cost more to own than the outcome warrants.

## Research external options when they could change the architecture

Investigate current commercial services, open-source projects, APIs, platforms, infrastructure, standards, or emerging technologies that could address a material gap or improve an existing composition. Prefer primary sources for actual functionality, terms, interfaces, and availability; seek independent evidence for maturity, reliability, and real-world fit. Compare what matters to the decision, such as:

- Functional fit, maturity, support model, and operating reliability.
- Price, licensing, geographic availability, and usage or capacity limits.
- Integration effort, required data or permissions, security and privacy controls, and relevant compliance constraints.
- Portability, exit and migration options, provider dependence, and ongoing maintenance.

Verify material claims rather than repeating marketing language. Note source links and dates. When current research or access is unavailable, disclose the limitation and identify the unverified details.

## Choose purposeful composition and evolution

Compare the smallest viable arrangements: own, build, buy, integrate, reuse, standardize, replace, consolidate, defer, handle manually, or leave the gap open. Compare alternatives against the same intended outcomes and account for total lifecycle effort, lead time, ownership, coordination, security, resilience, failure isolation, and reversibility.

Favor clear ownership, explicit contracts, replaceable modules, and independent evolution where boundaries are real. Make the meaning, authority, and operational responsibilities behind an exchange clear; a shared protocol cannot resolve incompatible data meaning, ownership, permissions, or process. Preserve data ownership and security boundaries.

Share or centralize a capability only when recurring common needs create enough operational benefit to justify coordination, governance, blast radius, and failure propagation. Avoid universal gateways, mandatory orchestration, shared databases, uniform stacks, and broad integration graphs without evidence that they improve the outcomes. Keep unrelated products and workflows independent when a connection adds no meaningful value.

Identify credible future workflows that current capabilities already make possible or could enable with a small step. Prepare now when a reversible step with low ongoing cost can materially reduce future lead time or preserve a useful option. Defer larger or sticky investment until demand or an operational need is demonstrated. Consider preparation cost, integration lead time, dependency risk, reversibility, and maintenance.

Recommend a proportionate target architecture and incremental evolution. Show what composes, what remains independent, who owns each important boundary, and which dependencies must be addressed first. Sequence work around useful outcomes and explicit integration checks. Define how to verify the proposed capability, contract, end-to-end workflow, and failure behavior; mark anything that remains a design proposal as unverified.

## Keep adjacent responsibilities distinct

- **Capability architecture** decides how capabilities fit together, what is missing, and how the system should evolve coherently.
- **Product strategy** decides product necessity, positioning, and investment. Architecture can inform those decisions without taking them over.
- **Strategic foresight** investigates emerging change and plausible futures. Use credible future requirements here without turning every architecture assessment into a foresight study.
- **Outcome evaluation** assesses realized outcomes, causal contribution, and demonstrated value. A coherent target design is not evidence that an outcome was achieved.
- **Complexity reduction** removes unjustified lifecycle burden within a chosen direction. Include lifecycle burden in architecture comparisons without taking over that simplification decision.
- **Economic capture** finds reachable commercial opportunities and value capture. Assess technical and operational fit here without making the commercial case by default.
- **Agent-native engineering** designs and implements reliable programmatic workflows. Define where such a capability fits; use that skill for interface and workflow implementation when needed.

These skills can complement one another when their distinct decisions are also in scope, but none is a prerequisite for this skill.

## Communicate the assessment

Lead with the architectural assessment and highest-leverage opportunities. For a substantive ecosystem evaluation, include the relevant parts of the current capability and dependency map; ownership and responsibility boundaries; missing, duplicated, underused, or poorly connected capabilities; internal and external composition options; recommended ownership and integration decisions; target architecture and sequencing; readiness priorities, deferred investments, risks, and verification conditions.

Keep routine results concise. Scale inspection and research to system complexity, consequences, and the decision. Use diagrams or dependency maps when they materially improve understanding. Avoid exhaustive audits, arbitrary numerical scores, fixed frameworks, and a mandatory report template.

## Research foundations

These sources inform selective principles; they are not required methods or compliance checklists:

- [Capability-Based Planning: The Link Between Strategy and Enterprise Architecture, The Open Group](https://publications.opengroup.org/w16c) — connect intended outcomes and capabilities to the architecture and delivery choices needed to support them.
- [Leverage Points: Places to Intervene in a System, Donella Meadows Project](https://donellameadows.org/archives/leverage-points-places-to-intervene-in-a-system/) — examine information flows, rules, feedback, and system goals, not only component-level changes.
- [Wardley Mapping FAQ](https://www.wardleymaps.com/faqs/what-is-wardley-mapping) — start from user value, then consider components, dependencies, evolution, and build-or-buy choices.
- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) — shared platforms can reduce repeated work and improve reliability when they serve common users and needs; that does not justify a platform by default.
- [Baldwin and Clark on modularity and design rules](https://web.mit.edu/sis07/www/baldwin.pdf) — independent modules need explicit architecture, interfaces, and integration tests, and modularity has to fit the system.
- [European Interoperability Framework levels](https://interoperable-europe.ec.europa.eu/node/707252) — meaningful interoperability spans legal, organizational, semantic, and technical concerns.
- [U.S. GAO IT Investment Management Framework](https://www.gao.gov/assets/gao-04-394g.pdf) — assess technology investments in portfolio context, including lifecycle costs, architecture overlap, and interoperability.
