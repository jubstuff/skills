---
name: domain-walkthrough
description: Read a repository with a business and domain-model lens and write a `domain-walkthrough.md` that explains the core entities, terminology, rules, lifecycle states, permissions, and operational concepts of the product. Use this whenever the user wants domain onboarding, a business logic walkthrough, an entity map, a rules and workflow overview, or a new designer, developer, or product person to understand the product's underlying concepts from the repository.
---

# Domain Walkthrough

Create a domain onboarding document for a repository so someone new can quickly understand the product's core concepts, business objects, rules, and lifecycle logic.

## Goal

Write `domain-walkthrough.md` in the target repository.

The walkthrough should be domain-first. It should help a new designer, developer, or product person understand what concepts the product is built around, how those concepts relate, and which rules seem to govern them.

## Workflow

1. Read the repository with a domain lens before outlining anything. Start with the files most likely to expose business concepts: schemas, model definitions, database migrations, API contracts, validation logic, state machines, policy or permission code, seed data, tests, docs, fixtures, route names, UI copy, and feature folders.
2. Identify the core nouns and verbs of the system. Reconstruct the important entities, roles, events, workflows, and lifecycle transitions from names that recur across the repository.
3. Group the domain into bounded areas or concept clusters. Prefer the structure that would make the business model easiest to explain to a new teammate.
4. For each core entity or concept, explain what it appears to represent, which key fields or states matter, what actions happen to it, and which other entities it relates to.
5. Extract the visible rules of the system when the evidence supports it: permissions, validations, status transitions, invariants, quotas, billing rules, scheduling rules, review gates, or other business constraints.
6. Reconstruct the main domain workflows when the evidence supports it: creation, approval, assignment, publication, fulfillment, syncing, archival, or other lifecycle paths.
7. Write `domain-walkthrough.md` in the repo root.
8. Re-check the walkthrough against the source before finishing. If a rule, entity meaning, or workflow could not be verified, say that clearly.

## What To Cover

Cover the domain in a sequence like this unless the repo suggests a better order:

1. What business or operational problem the product appears to model
2. The core entities, roles, and terminology
3. Relationships between the main entities
4. Lifecycle states, transitions, and major workflows
5. Rules, permissions, validations, and important invariants
6. Integrations or external systems that affect the domain model
7. Major unknowns, ambiguities, or areas not inspected deeply

If the repository is large, focus on the main domain model first and briefly note the areas you did not verify in depth.

If the repository is a framework, SDK, or infrastructure tool rather than a business app, reframe the walkthrough around the conceptual model exposed to developers: resources, primitives, contracts, configuration concepts, and allowed transitions.

## Output Requirements

The walkthrough should:

- explain the business concepts and rules, not just the implementation
- connect entities, roles, and workflows into one coherent mental model
- distinguish explicit evidence from inference
- surface the vocabulary a new teammate needs to use correctly
- connect claims back to repository evidence such as schema names, API shapes, validation logic, policy code, tests, fixtures, or UI copy
- avoid becoming a pure product tour or a code architecture document

Use short source snippets only when they materially clarify an entity shape, enum, policy rule, lifecycle transition, or domain contract.

Use Mermaid diagrams only when they make an entity map or workflow state transition meaningfully easier to understand.

## Recommended Structure

Use this structure in `domain-walkthrough.md`, adapting section names to fit the repo:

```markdown
# [Project Name] Domain Walkthrough

## What this system seems to model

## Core concepts and terminology

## Entity and relationship map

### 1. [Entity or concept cluster]

### 2. [Entity or concept cluster]

## Lifecycles and workflows

## Rules, permissions, and invariants

## External dependencies on the domain

## Mature areas, ambiguities, and open questions
```

## Guardrails

- Do not invent business meaning that the repository does not support.
- Do not treat implementation helpers or internal technical artifacts as first-class domain concepts unless the repository clearly does.
- Do not assume a lifecycle, permission rule, or validation exists unless there is evidence for it.
- Do not collapse the document into UX flows or architecture unless they directly explain domain behavior.
- When schemas, tests, docs, UI copy, and code disagree, call out the inconsistency instead of silently reconciling it.
