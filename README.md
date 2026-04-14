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
```

This layout is intentionally simple so skill installers can discover skills by scanning the repository for `SKILL.md` files.
