---
name: product-walkthrough
description: Read a repository with a product lens and write a `product-walkthrough.md` that explains what the product does, which features and modules exist, how someone would use them, and the overall capability map. Use this whenever the user wants product onboarding, a feature tour, a module map, a capability overview, or a new designer, developer, or product person to understand the breadth of a product from the repository.
---

# Product Walkthrough

Create a product onboarding document for a repository so someone new can quickly understand what the product appears to be, what it can do, and how its pieces fit together.

## Goal

Write `product-walkthrough.md` in the target repository.

The walkthrough should be product-first, not implementation-first. It should help a new designer, developer, or product person build a usable mental map of the product surface area.

## Workflow

1. Read the repository with a product lens before outlining anything. Start with the files most likely to expose user-facing behavior: README files, routes, navigation, page and screen components, feature folders, API surfaces, fixtures, demo data, Storybook stories, tests, docs, and seed data.
2. Identify what is explicit versus inferred. Ground claims in visible routes, UI copy, tests, screenshots, examples, API names, or configuration. If a conclusion is inferred, label it as inferred.
3. Group the product into modules, surfaces, or capability areas. Prefer the structure that would make the product easiest to explain to a new teammate.
4. For each module or capability, explain what someone can do, where that capability seems to live, and what dependencies or setup it appears to require.
5. Reconstruct the main user journeys when the evidence supports it: getting started, primary day-to-day workflows, admin or configuration flows, and major edge or advanced paths.
6. Write `product-walkthrough.md` in the repo root.
7. Re-check the walkthrough against the source before finishing. If an area could not be verified from the repository, say that clearly.

## What To Cover

Cover the product in a sequence like this unless the repo suggests a better order:

1. What the product appears to be and who it appears to serve
2. The main product surfaces, modules, or workspaces
3. The key actions or jobs a user can perform
4. How someone would move through the product day to day
5. Roles, permissions, plans, configuration, or operational setup if visible
6. Integrations, automation, or extension points that expand the product's reach
7. Major unknowns, gaps, or areas not inspected deeply

If the repository is large, focus on the main product surfaces first and briefly note the areas you did not verify in depth.

If the repository is a library or platform rather than a traditional end-user app, reframe the walkthrough around the developer-facing product: what consumers can build, configure, or extend with it.

## Output Requirements

The walkthrough should:

- explain the product surface area, not just the code structure
- group features into a coherent capability map
- show how a new teammate would think about using the product
- distinguish confirmed behavior from inference
- connect product behavior back to evidence in the repository
- avoid becoming a directory dump or an architecture document

Use short source snippets only when they materially clarify a feature name, route shape, role model, or product contract.

Use Mermaid diagrams only when they make the module map or user journey meaningfully easier to understand.

## Recommended Structure

Use this structure in `product-walkthrough.md`, adapting section names to fit the repo:

```markdown
# [Project Name] Product Walkthrough

## What this product seems to be

## Who it appears to serve

## Product map

### 1. [Module or surface]

### 2. [Module or surface]

## Core user journeys

## Feature and capability inventory

## Roles, configuration, and integrations

## What looks mature vs. what looks partial

## Evidence and open questions
```

## Guardrails

- Do not invent screens, flows, or personas that the repository does not support.
- Do not reduce the document to architecture, startup flow, or internal abstractions unless they directly explain product behavior.
- Do not imply a feature is user-facing if the only evidence is an internal helper or unfinished stub.
- Do not assume navigation or UX details that are not visible in the repository.
- When screenshots, stories, tests, and routes disagree, call out the inconsistency instead of smoothing it over.
