---
name: marketing-walkthrough
description: Read a repository and its available market-facing evidence with a B2B SaaS marketing lens, then write `marketing-walkthrough.md` as the evidence-backed messaging foundation for websites, decks, campaigns, launches, and sales assets. Use when the user wants a marketing walkthrough, positioning or messaging foundation, ideal-customer and value-proposition synthesis, website messaging basis, deck narrative, or one source of truth for product marketing.
---

# Marketing Walkthrough

Create the durable marketing foundation for a B2B SaaS product. Explain why a specific buyer should care, believe, and act, then translate that logic into a message system other assets can reuse.

This lens complements the other walkthroughs:

- `product-walkthrough` establishes what people can do with the product.
- `domain-walkthrough` establishes the business concepts and rules it models.
- `marketing-walkthrough` establishes who it matters to, why it matters, how it is distinct, and which claims the evidence can support.

## Goal

Write `marketing-walkthrough.md` in the target repository.

Make it a source of truth for future copy, not a collection of finished campaign copy. A website, presentation, sales narrative, launch brief, or content plan should be derivable from it without reinventing the positioning.

## Evidence Standard

Build the messaging from evidence and label its confidence:

- **Confirmed**: stated directly by reliable first-party evidence or repeatedly demonstrated by the product.
- **Inferred**: strongly suggested by multiple signals but not explicitly validated.
- **Hypothesis**: strategically plausible and worth testing, with limited supporting evidence.
- **Unknown**: material to the messaging but unsupported by the available sources.

Prioritize evidence in this order:

1. Customer language: interviews, call notes, reviews, testimonials, case studies, support themes, win/loss notes, and sales objections
2. Commercial evidence: pricing, packaging, proposals, buyer-facing decks, conversion pages, campaign results, and sales collateral
3. Product evidence: live UI copy, routes, workflows, permissions, integrations, demos, fixtures, tests, docs, and existing walkthroughs
4. Company assertions: README files, strategy notes, current website copy, brand documents, and launch plans
5. Market evidence: current competitor pages, category conventions, analyst material, and credible industry research when these sources are in scope
6. Reasoned inference from the evidence above

Treat code as strong evidence of capability and weak evidence of demand, buyer priority, or business outcome. Preserve customer phrasing when it exists. Mark proposed language as synthesis rather than customer verbatim.

## Workflow

### 1. Inventory the evidence

Read the repository before outlining. Search for existing `product-walkthrough.md`, `domain-walkthrough.md`, and design or code walkthroughs, then inspect the underlying sources rather than treating walkthroughs as proof.

Look across README files, docs, routes, navigation, UI copy, onboarding, pricing and billing logic, role and permission models, integrations, demo data, fixtures, tests, analytics events, website files, decks, case studies, testimonials, sales material, research notes, and strategy documents. Inspect public market sources only when they are available and in scope.

Create a working evidence ledger that records the claim, source, confidence label, and marketing implication. Complete this step when every major conclusion in the planned document can point to evidence or is explicitly marked as a hypothesis or unknown.

### 2. Reconstruct the buying context

Identify:

- the category buyers are likely to place the product in
- the best-supported ideal customer profile, including company and situation attributes
- the buying committee: user, champion, decision-maker, economic buyer, technical evaluator, and blocker where evidenced
- trigger events that make the problem urgent
- the jobs buyers are trying to complete
- functional, economic, emotional, and organizational pains
- the stakes of leaving the problem unsolved
- the status quo and other alternatives, including manual work and doing nothing

Separate users from buyers and firmographic fit from situational fit. Complete this step when every audience, pain, and buying-role assertion carries a confidence label and unsupported personas remain hypotheses.

### 3. Establish the positioning

Synthesize a clear positioning thesis from the evidence:

- **For whom**: the narrowest defensible high-value audience
- **In what situation**: the trigger, job, or constraint that creates demand
- **Against what**: the actual status quo or competitive alternative
- **What promise**: the primary outcome the product enables
- **Through what mechanism**: the capabilities or approach that make the promise credible
- **Why this product**: meaningful differences that matter to the buyer
- **Why believe it**: proof, trust signals, and claim boundaries

Choose category language deliberately: it should help the right buyer understand the product without erasing meaningful differentiation. Complete this step when the positioning can be expressed in one precise paragraph and each part traces to the evidence ledger.

### 4. Build the message house

Turn the positioning into a reusable message hierarchy:

1. One core promise
2. Three to five value pillars
3. Supporting capabilities beneath each pillar
4. Buyer outcomes and stakes connected to each capability
5. Proof or a clearly named proof gap for each claim
6. Relevant objections and responses

Use the chain **feature → capability → buyer outcome → business value → proof**. Keep distinct outcomes separate rather than collapsing them into broad words such as “better,” “faster,” or “seamless.” Complete this step when every value pillar has a distinct role, an audience relevance, and a proof status.

### 5. Create the reusable language system

Derive consistent expressions of the same positioning at different resolutions:

- category and product descriptor
- one-sentence pitch
- short company description
- longer product narrative
- value-pillar headlines and supporting points
- approved vocabulary grounded in customer or product language
- high-risk claims that require validation before publication
- concise objection responses

Keep the meaning stable as the length changes. Complete this step when the short and long versions make the same audience, problem, promise, and differentiator recognizable.

### 6. Translate the foundation into asset narratives

Define how the message system should adapt by audience, funnel stage, and asset job. At minimum, map:

- website homepage and key solution pages
- sales or product deck
- launch announcement
- campaign and paid creative
- lifecycle email and sales outreach
- case study and customer proof
- product marketing or enablement collateral

For each asset, specify its audience, awareness stage, communication job, lead message, supporting proof, and next action. Provide narrative architecture rather than fully writing every asset unless the user asks for copy. Complete this step when every listed asset can draw from the same message house without introducing a new positioning claim.

### 7. Write and audit the walkthrough

Write `marketing-walkthrough.md` in the repository root. Link important claims to repository paths and name external sources precisely. Distinguish current messaging from recommended messaging.

Re-check the finished document for contradictions, unsupported outcomes, blurred buyer roles, generic claims, and value pillars without proof. Finish only when every material marketing claim is either supported and traceable or visibly labeled inferred, hypothesis, or unknown.

## Recommended Structure

Adapt headings to the evidence, but preserve the decision layers:

```markdown
# [Product Name] Marketing Walkthrough

## Executive messaging brief

## Evidence base and confidence

## Market and category context

## Ideal customer profile

## Buying committee

## Jobs, triggers, pains, and stakes

## Status quo and alternatives

## Positioning thesis

## Differentiation and reasons to believe

## Message house

### Core promise

### Value pillar 1: [Outcome]

### Value pillar 2: [Outcome]

### Value pillar 3: [Outcome]

## Claims and proof map

## Objections and responses

## Core messaging at multiple lengths

## Vocabulary and voice signals

## Asset narrative map

### Website

### Decks

### Campaigns, lifecycle, and enablement

## Validation priorities and open questions
```

Use compact tables for repeated mappings such as buying roles, value pillars, proof, objections, and asset adaptation. Use Mermaid only when a buying journey or message hierarchy becomes materially clearer as a diagram.

## Output Requirements

The walkthrough should:

- make the target audience, buying situation, promise, differentiation, and proof easy to find
- connect product facts to buyer outcomes without presenting inferred outcomes as fact
- retain one coherent positioning across short copy, long narrative, and asset guidance
- trace consequential claims to repository or external evidence
- expose the highest-value research and proof gaps
- be specific enough that another agent can draft an asset from it without making up strategy

## Guardrails

- Prefer the narrowest audience and strongest claim the evidence supports.
- Frame alternatives from the buyer's real choices, including spreadsheets, services, internal tools, inertia, and direct competitors.
- Express differentiated value in buyer terms, then connect it to the product mechanism that makes it credible.
- Reserve quantified outcomes, superiority claims, and competitor comparisons for claims with current proof.
- Preserve disagreement between product behavior, company messaging, and customer evidence as a visible finding.
- Keep brand voice observations descriptive and evidence-led when no explicit voice guide exists.
- Treat missing evidence as a validation priority rather than filling the gap with generic SaaS language.
