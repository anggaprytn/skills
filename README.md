# Reusable Agent Skills

An open-source collection of portable strategic, product, and engineering workflows for compatible agent runtimes. Each skill is self-contained, uses the Agent Skills format, and keeps optional guidance in linked resources.

## Catalog

- **[agent-native-engineering](skills/agent-native-engineering/SKILL.md)** — design and operate secure, discoverable programmatic workflows that authorized agents can complete with minimal human intervention.
- **[capability-architecture](skills/capability-architecture/SKILL.md)** — assess how capabilities across workflows, applications, infrastructure, and providers should fit together, where gaps or leverage exist, and how a system should evolve coherently.
- **[complexity-reduction](skills/complexity-reduction/SKILL.md)** — eliminate unjustified system complexity while preserving essential capability, safeguards, and long-term sustainability.
- **[demo-led-acquisition](skills/demo-led-acquisition/SKILL.md)** — turn qualified commercial opportunities into buyer-relevant evidence and paid commitments through bounded, purposeful demonstrations.
- **[economic-capture](skills/economic-capture/SKILL.md)** — discover economically accessible opportunities and turn operator-specific advantages into evidence-based commercial decisions and measurable value capture.
- **[outcome-evaluation](skills/outcome-evaluation/SKILL.md)** — assess realized outcomes, causal contribution, net value, and transferable lessons, including prospective evaluation planning.
- **[product-strategy](skills/product-strategy/SKILL.md)** — evaluate product necessity, positioning, alternatives, technology exposure, and investment decisions with evidence.
- **[product-design](skills/product-design/SKILL.md)** — diagnose, design, refine, and validate software-product experiences with rendered prototypes and explicit approval gates.
- **[experience-director](skills/experience-director/SKILL.md)** — create distinctive visual identities, crafted compositions, signature interactions, and purposeful motion for software experiences.
- **[strategic-foresight](skills/strategic-foresight/SKILL.md)** — investigate emerging change, plausible futures, and evidence-based strategic positioning across domains.

## Structure

```text
skills/<skill-name>/
├── SKILL.md          # Required metadata and workflow instructions
├── references/       # Optional task-specific guidance
├── scripts/          # Optional repeatable helpers
└── assets/           # Optional files used in generated work
```

Include optional directories only when they support the skill's workflow. Keep each skill's `SKILL.md` as its entry point and link to supporting resources from it.

## Use

Point a compatible agent runtime to a skill directory using that runtime's documented discovery or installation method. Keep the directory intact so relative links and optional resources remain available. Invoke the skill by name or through the runtime's task-selection behavior.

## Validate

Use the official [`skills-ref`](https://github.com/agentskills/agentskills/tree/main/skills-ref) validator:

```sh
for skill in skills/*/; do
  [ -f "${skill}SKILL.md" ] || continue
  skills-ref validate "$skill"
done
```

The GitHub Actions workflow validates every skill directory on pushes and pull requests. See the [Agent Skills specification](https://agentskills.io/specification) for the portable skill format.

## License

Released under the [MIT License](LICENSE).
