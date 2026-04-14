# jubstuff/skills

Custom Agent Skills collected in a GitHub repository so they can be installed with:

```bash
npx skills add jubstuff/skills
```

## Available skills

- `codebase-walkthrough` - Reads a codebase, plans a teaching order, and writes a detailed `walkthrough.md` focused on implementation, architecture, and engineering onboarding.
- `design-walkthrough` - Reads a repository with a design lens and writes `design-walkthrough.md` to explain information architecture, screens, flows, interaction patterns, and design system signals.
- `domain-walkthrough` - Reads a repository with a business/domain lens and writes `domain-walkthrough.md` to explain entities, terminology, rules, permissions, and lifecycle logic.
- `product-walkthrough` - Reads a repository with a product lens and writes `product-walkthrough.md` to explain features, modules, user-facing capabilities, and the overall product map.
- `spec-interview` - Takes a rough idea, interviews the user in depth, and writes a concrete spec or plan once the important unknowns are resolved.

## Usage

The simplest invocation pattern is:

```text
Use <skill-name>.

[Describe the repository, idea, or goal.]
[Optionally specify the output file.]
```

Examples for each skill:

### `codebase-walkthrough`

```text
Use codebase-walkthrough.

Read this repository and write a walkthrough.md that explains how the codebase works from startup through the main execution paths.
Focus on architecture, core modules, integrations, and extension points.
```

### `design-walkthrough`

```text
Use design-walkthrough.

Read this repository with a UX and design lens.
Map the main screens, navigation, flows, interaction patterns, and design system signals, then write design-walkthrough.md.
```

### `domain-walkthrough`

```text
Use domain-walkthrough.

Read this repository with a business/domain-model lens.
Explain the key entities, terminology, lifecycle states, rules, permissions, and workflows, then write domain-walkthrough.md.
```

### `product-walkthrough`

```text
Use product-walkthrough.

Read this repository with a product lens.
Explain what the product does, which modules and features exist, how someone would use it, and write product-walkthrough.md.
```

### `spec-interview`

```text
Use spec-interview.

Idea: a lightweight internal tool for customer success to track renewal risk and next actions.

Interview me in depth about product shape, UX, technical constraints, rollout, edge cases, and tradeoffs.
Keep going until the major unknowns are resolved, then write the result to spec.md.
```

You can bias the output by saying things like:

- `Bias toward implementation planning`
- `Bias toward product and UX`
- `Be aggressive about edge cases and failure modes`
- `Write to docs/<name>.md instead`

## Repository layout

Each skill lives in its own folder and contains a `SKILL.md` file:

```text
skills/
  codebase-walkthrough/
    SKILL.md
  design-walkthrough/
    SKILL.md
  domain-walkthrough/
    SKILL.md
  product-walkthrough/
    SKILL.md
  spec-interview/
    SKILL.md
```

This layout is intentionally simple so skill installers can discover skills by scanning the repository for `SKILL.md` files.
