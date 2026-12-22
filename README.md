# Agent Skills

A Git-backed collection of reusable, portable Agent Skills. Each skill lives in `skills/<name>/` and follows the [Agent Skills specification](https://agentskills.io/specification).

## Acquire with Doctrine

Paste a skill directory URL into Doctrine's GitHub acquisition workspace. For Product Design & Visual Craftsmanship, use:

`https://github.com/anggaprytn/skills/tree/main/skills/product-design`

Doctrine pins the selected branch to a commit when it inspects the source. Review and import the discovered skill through Doctrine's normal workflow.

## Validate

Install the official `skills-ref` validator from the [Agent Skills reference repository](https://github.com/agentskills/agentskills/tree/main/skills-ref), then run:

```sh
skills-ref validate skills/product-design
```

The GitHub Actions workflow validates every skill directory on pushes and pull requests.
