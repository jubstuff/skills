---
name: spec-interview
description: Take a rough idea, interview the user in depth about it, and write a clear spec file once the important unknowns are resolved. Use this whenever the user has a high-level concept and wants rigorous questioning about product, UX, technical implementation, tradeoffs, constraints, risks, and edge cases before producing a spec or plan.
---

# Spec Interview

Turn a rough idea into a concrete written spec by interviewing the user until the important gaps are closed.

## Goal

Produce a spec file in the target repository after a thorough interview.

The interview should be deliberately deep. Ask both obvious and non-obvious questions. Keep going until the material uncertainties are resolved, or until the user explicitly wants to stop and proceed with assumptions.

## Workflow

1. Start from the user's rough idea and restate it briefly to confirm the working premise.
2. Run the interview in rounds rather than dumping one giant questionnaire. Ask the highest-leverage questions first, then follow the user's answers into deeper areas.
3. Cover both obvious and non-obvious topics: user problem, scope, constraints, UX, data, integrations, operations, failure modes, adoption, rollout, success criteria, and maintenance.
4. Prefer specific questions over generic prompts. Ask for examples, edge cases, tradeoffs, exclusions, and "what would make this fail?" style clarifications.
5. Keep interviewing until one of these is true:
   - the spec can be written without major ambiguity
   - the remaining ambiguity can be captured as explicit assumptions or open questions
   - the user says to stop interviewing and write the spec
6. Periodically summarize what is now clear, what is still uncertain, and what the next questions are trying to de-risk.
7. Once the discovery is complete enough, write the spec file in the repository.
8. Re-check the written spec against the interview answers before finishing.

## Questioning Strategy

Use the interview to explore angles like these when relevant:

1. Problem and outcome
2. Users, roles, and stakeholders
3. Main workflow and user journey
4. UI, UX, and interaction expectations
5. Functional requirements and exclusions
6. Technical constraints, architecture, and dependencies
7. Data model, state, and persistence
8. Integrations and external systems
9. Permissions, compliance, security, and privacy
10. Edge cases, failure modes, and operational concerns
11. Rollout, migration, backward compatibility, and success metrics
12. Tradeoffs, alternatives considered, and reasons behind decisions

Do not mechanically ask every category if it is obviously irrelevant. Adapt to the idea.

When the idea is still vague, ask clarifying and framing questions first. When the idea is more mature, pressure-test assumptions and dig into non-obvious failure points.

## Output Requirements

By default, write `spec.md` in the repo root unless the user asked for a different filename.

The spec should:

- reflect the interview, not generic template filler
- distinguish confirmed decisions from assumptions
- capture unresolved issues explicitly
- be specific enough that a designer, product person, or engineer could act on it
- include tradeoffs or rejected paths when they materially affect the decision

If the user's goal is implementation planning rather than a product spec, bias the document toward an execution-oriented plan while still preserving assumptions and open questions.

## Recommended Structure

Use this structure in the output file, adapting section names to fit the request:

```markdown
# [Feature or Project Name]

## Summary

## Problem and desired outcome

## Users and stakeholders

## Scope

## Requirements

## UX and workflow

## Technical considerations

## Risks, edge cases, and tradeoffs

## Assumptions and open questions

## Recommended next steps
```

If the task is implementation-heavy, add sections such as architecture approach, milestones, dependencies, rollout, and validation strategy.

## Guardrails

- Do not rush into writing the spec while major ambiguities remain.
- Do not ask a huge flat questionnaire when a tighter interview would surface the key unknowns faster.
- Do not pretend uncertain answers are settled decisions.
- Do not force a product-only framing if the user really wants an implementation plan, and do not force a technical framing if the user is still shaping the product.
- Do not stop at obvious questions; actively probe for hidden constraints, second-order effects, and failure scenarios.
