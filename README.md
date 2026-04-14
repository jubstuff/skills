# jubstuff/skills

Custom Agent Skills collected in a GitHub repository so they can be installed with:

```bash
npx skills add jubstuff/skills
```

## Available skills

- `linear-walkthrough` - Reads a codebase, plans a teaching order, and writes a detailed `walkthrough.md` with source snippets and diagrams when helpful.

## Repository layout

Each skill lives in its own folder and contains a `SKILL.md` file:

```text
skills/
  linear-walkthrough/
    SKILL.md
```

This layout is intentionally simple so skill installers can discover skills by scanning the repository for `SKILL.md` files.
