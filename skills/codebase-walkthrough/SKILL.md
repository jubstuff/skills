---
name: codebase-walkthrough
description: Read a repository, figure out the best teaching order for the code, and write a detailed `codebase-walkthrough.md` that explains how the system works from start to finish. Use this whenever the user asks for a repo walkthrough, codebase tour, architecture explainer, engineering onboarding guide, linear explanation of how the code works, or wants a narrative read-through of a codebase with source snippets and diagrams.
---

# Codebase Walkthrough

Create a start-to-finish walkthrough of a repository for a new engineer who needs to understand how the code actually works.

This skill is implementation-first. If the user mainly wants product onboarding, feature breadth, module discovery, or "how would someone use this product?", use `product-walkthrough` instead.

## Goal

Write `codebase-walkthrough.md` in the target repository.

The walkthrough should be a teaching document, not a file inventory. It should explain the system in a deliberate reading order so someone can read top to bottom and build a correct mental model.

## Workflow

1. Read the codebase before outlining anything. Start with the files that define the runtime and shape of the project: package manifests, app entrypoints, bootstrapping code, routing, configuration, and top-level source directories.
2. Follow the real execution path. Trace how control and data move through the code instead of guessing from file names.
3. Build a short outline for the walkthrough before writing. Use the order that makes the system easiest to learn, not necessarily alphabetical or directory order.
4. Write `codebase-walkthrough.md` in the repo root.
5. Add short code snippets from the source whenever they clarify a key contract, control flow, or abstraction. Quote the real code rather than paraphrasing it.
6. Use Mermaid diagrams only when a flow, dependency chain, or state transition is genuinely easier to understand visually.
7. Re-check the walkthrough against the source before finishing. If something is inferred rather than explicit, say that clearly.

## What To Cover

Cover the code in a learning sequence like this unless the repo suggests a better order:

1. What the project is and what it appears to do
2. How it starts up
3. The main request, event, or execution flow
4. The core modules and data shapes
5. External integrations, persistence, and side effects
6. Tests, tooling, and extension points

If the repository is large, focus on the main path first and briefly note major areas you did not examine in depth.

## Output Requirements

The walkthrough should:

- explain why each piece matters, not just what file it lives in
- connect files into one coherent narrative
- call out important invariants, conventions, and gotchas
- include source snippets where they materially improve understanding
- stay detailed, but avoid turning into a directory dump

## Recommended Structure

Use this structure in `codebase-walkthrough.md`, adapting section names to fit the repo:

```markdown
# [Project Name] Walkthrough

## What this project is

## Mental model

## Linear walkthrough

### 1. Entry point and startup

### 2. Main flow

### 3. Core abstractions

### 4. Integrations and side effects

### 5. Tests and supporting tooling

## End-to-end flow

## Key invariants and gotchas

## Where to change things

## Open questions
```

## Guardrails

- Do not claim to understand files you did not inspect.
- Do not pad the walkthrough with every helper or every directory.
- Do not use Mermaid just to make the document look richer.
- Prefer a few well-chosen snippets over many long ones.
- When behavior depends on configuration or conventions, point that out explicitly.
- Do not turn this into a product tour unless the user explicitly asks for both code and product perspectives.
