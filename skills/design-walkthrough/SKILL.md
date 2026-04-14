---
name: design-walkthrough
description: Read a repository with a design and UX lens and write a `design-walkthrough.md` that explains the product's screens, flows, navigation, information architecture, UI patterns, states, and design system signals. Use this whenever the user wants design onboarding, a UX walkthrough, a screen map, an information architecture overview, or a new designer, developer, or product person to understand how the experience is structured from the repository.
---

# Design Walkthrough

Create a design onboarding document for a repository so someone new can quickly understand how the product experience is organized and what interface patterns shape it.

## Goal

Write `design-walkthrough.md` in the target repository.

The walkthrough should be experience-first. It should help a new designer, developer, or product person understand the product's information architecture, major flows, screen patterns, component usage, and UI consistency.

## Workflow

1. Read the repository with a design lens before outlining anything. Start with the files most likely to expose user experience: routes, layouts, navigation, page and screen components, Storybook stories, design system folders, token files, screenshots, mocks, tests, fixtures, seeds, and README or docs files that describe flows.
2. Identify the product surfaces and the paths between them. Reconstruct navigation, hierarchy, and flow transitions from route trees, layouts, links, screen names, UI copy, stories, and tests.
3. Group the experience into modules, workspaces, or journey segments. Prefer the structure that would make the product easiest to orient within as a new teammate.
4. For each major screen or flow, explain the purpose, the typical user actions, the important states, and the interaction patterns that seem to define the experience.
5. Extract visible design system signals when the evidence supports it: layout patterns, spacing rhythms, typography choices, reusable components, state handling, responsiveness, accessibility affordances, and token usage.
6. Note inconsistencies, gaps, and unfinished areas only when they are materially visible in the repository. Frame them as evidence-backed observations, not subjective design critique.
7. Write `design-walkthrough.md` in the repo root.
8. Re-check the walkthrough against the source before finishing. If a flow or pattern could not be verified, say that clearly.

## What To Cover

Cover the design in a sequence like this unless the repo suggests a better order:

1. What the experience appears to be and how it is organized
2. Main navigation, information architecture, and screen groups
3. Primary user journeys and handoffs between screens or states
4. Key page templates, reusable interaction patterns, and component families
5. Empty, loading, error, success, admin, and edge states if visible
6. Responsive behavior, accessibility cues, theming, and tokenization if visible
7. Areas that look mature, inconsistent, partial, or unverified

If the repository is large, focus on the most important user-facing surfaces first and briefly note the areas you did not inspect deeply.

If the repository is mostly a design system or component library, reframe the walkthrough around composition patterns, tokens, component categories, and likely usage contexts rather than end-user flows.

## Output Requirements

The walkthrough should:

- explain how the experience is structured, not just where files live
- connect screens, flows, and reusable UI patterns into one coherent map
- distinguish explicit evidence from inference
- highlight interaction states and experience conventions that matter to a new teammate
- connect claims back to repository evidence such as routes, stories, component names, tokens, screenshots, or tests
- avoid becoming a code architecture document or a generic design critique

Use short source snippets only when they materially clarify a route structure, navigation model, component API, token definition, or state pattern.

Use Mermaid diagrams only when they make the screen map, IA, or journey flow meaningfully easier to understand.

## Recommended Structure

Use this structure in `design-walkthrough.md`, adapting section names to fit the repo:

```markdown
# [Project Name] Design Walkthrough

## What this experience seems to be

## Information architecture

## Navigation and screen map

### 1. [Area, workspace, or flow]

### 2. [Area, workspace, or flow]

## Core interaction patterns

## States and edge cases

## Design system signals

## Responsive, accessibility, and theming notes

## Mature areas, inconsistencies, and open questions
```

## Guardrails

- Do not invent screens, navigation paths, or UX rationale that the repository does not support.
- Do not turn this into a purely visual critique or a list of aesthetic opinions.
- Do not assume a component is part of the real product experience if it only appears as an isolated experiment or unfinished stub.
- Do not collapse the document into implementation details unless they directly explain the experience.
- When routes, stories, mocks, tests, and screenshots disagree, call out the inconsistency instead of resolving it silently.
