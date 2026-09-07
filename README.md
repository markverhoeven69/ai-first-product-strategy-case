# From Document Management to Decision Management

## An AI-First Product Strategy Case Study

> A product strategy case exploring how AI could transform a document-centric
> B2B SaaS product from storing and processing information toward
> evidence-grounded decision support.

This case was developed during a real Senior AI Product Manager selection
process. It represents independent product discovery and strategy work, not a
product implemented by or at the company used as context.

## Executive summary

Document-centric workflows are usually designed around collecting, finding,
and processing information. AI changes the product question:

> If a system can understand the evidence inside documents, should the product
> stop at document management—or help users prepare better decisions?

My working thesis was that documents would remain essential, especially in
regulated workflows, but increasingly act as **evidence objects** within a
decision process.

I explored this thesis through market and competitor research, explicit
hypotheses and falsification criteria, a proposed AI-first experience,
evaluation and governance design, product-economics assumptions, and a
prototype brief.

This is a **strategy and discovery case**. It does not claim customer
validation, production deployment, or adoption by the company used as context.

## The product challenge

In document-heavy B2B workflows, users often spend substantial effort:

- finding the correct information across multiple documents;
- checking whether required evidence is complete;
- connecting evidence to policy or workflow requirements;
- identifying contradictions and missing information;
- preparing a decision that another person must review;
- documenting why a decision was made.

Improving document search or extraction can reduce effort, but it may not
change the highest-value part of the workflow: **reaching a decision that is
evidence-based, explainable, and auditable**.

## Why AI changes the product question

The conventional product question is:

> How can we make document handling faster?

The AI-first question is:

> How can we help a user understand whether the available evidence is
> sufficient to make a decision—and show why?

That reframing moves the value proposition:

```text
Store documents
→ Find information
→ Extract fields
→ Understand evidence
→ Prepare a decision
→ Support human action
```

The opportunity is not to remove human accountability. It is to reduce the
work required to reach a well-supported decision.

## Product thesis

### Working hypothesis

**Document management can evolve into decision management when AI turns
unstructured documents into traceable evidence, exposes uncertainty, and
prepares decisions for human approval.**

This thesis would be rejected or revised if discovery showed that:

- target users primarily value document-processing efficiency;
- users do not understand or trust the idea of decision readiness;
- users do not meaningfully influence the final decision;
- evidence traceability is insufficient for review;
- customers will not pay for decision support beyond existing workflow tools.

## Discovery approach

The case followed a discovery-to-strategy sequence:

1. Frame the current product and market problem.
2. Research the market and competitive landscape using public information.
3. Identify where AI may change user value rather than add a feature.
4. Convert strategic beliefs into falsifiable hypotheses.
5. Design a focused prototype experiment.
6. Define evaluation, trust, governance, and human-control boundaries.
7. Model economic assumptions and routing choices.
8. Translate the direction into a proposed roadmap and product requirements.

The purpose was not to produce a polished AI vision. It was to identify what
would need to be true before committing to the direction.

Read [Discovery and strategy](docs/discovery-and-strategy.md) for the deeper
product reasoning.

## From documents to decisions

The proposed experience focused on a compact decision flow:

```mermaid
flowchart LR
    A["Document and workflow input"]
    B["Contextual understanding"]
    C["Evidence extraction"]
    D["Completeness and<br/>contradiction checks"]
    E["Decision-readiness view"]
    F["Confidence, citations,<br/>and uncertainty"]
    G["Human review"]
    H["Human decision"]
    I["Workflow action<br/>and audit trail"]
    J["Feedback for evaluation"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
    J -. "review before product changes" .-> B

    classDef deterministic fill:#dbeafe,stroke:#2563eb,color:#111827;
    classDef ai fill:#fef3c7,stroke:#d97706,color:#111827;
    classDef human fill:#dcfce7,stroke:#16a34a,color:#111827;

    class A,D,I,J deterministic;
    class B,C,E,F ai;
    class G,H human;
```

This diagram is a **proposed product flow**, not a production architecture.

## Proposed AI-first experience

The prototype brief concentrated on three questions:

1. **What evidence is present or missing?**
2. **How does each conclusion trace back to source material?**
3. **Is the case ready for a human decision?**

The proposed experience included:

- document intake with missing-information signals;
- an evidence view connecting extracted facts to their sources;
- a decision-readiness summary;
- visible confidence and uncertainty;
- human confirmation, override, or escalation;
- an audit trail of evidence and decisions.

The case contains a prototype design brief and experiment plan. It does not
claim a live AI implementation.

## Evaluation strategy

The evaluation design separates:

| Layer | Core question |
|---|---|
| **Extraction quality** | Did the system identify the relevant evidence correctly? |
| **Completeness** | Did it detect missing or contradictory information? |
| **Grounding** | Can every material conclusion be traced to a source? |
| **Decision quality** | Is the prepared assessment useful to an expert reviewer? |
| **Calibration** | Does expressed confidence match observed reliability? |
| **Human behavior** | Do users appropriately accept, challenge, or override the AI? |

Numeric thresholds in the original case were design targets, not measured
performance.

## Trust and guardrails

The proposed product boundary was explicit:

- AI may organize evidence and prepare a decision.
- AI must expose missing information and uncertainty.
- Material conclusions require source citations.
- Low-confidence or high-impact cases require human review.
- Users must be able to inspect, challenge, and override the assessment.
- The human remains accountable for the final regulated decision.
- AI does not autonomously approve, reject, report, or take consequential
  external action.

Trust infrastructure is part of the product, not a compliance layer added
after the experience is designed.

See [Evaluation and guardrails](docs/evaluation-and-guardrails.md).

## Product economics and model decisions

The case explored a routing hypothesis:

- use lower-cost models or deterministic logic for high-volume,
  well-structured tasks;
- reserve stronger reasoning capabilities for ambiguous, high-value steps;
- price the product around workflow value rather than token consumption;
- track AI cost per completed workflow, not only cost per model request.

The routing mix, workflow costs, pricing, and margins were working assumptions
for validation—not observed economics.

## What I would validate before scaling

1. Do users understand and value “decision readiness”?
2. Does the proposed experience reduce review effort without reducing trust?
3. Can every material conclusion remain traceable to source evidence?
4. Do confidence and escalation rules produce appropriate human behavior?
5. Which steps genuinely require AI, and which should remain deterministic?
6. Does the value created justify the inference and human-review costs?
7. Does the product remain clearly assistive rather than autonomous?
8. Which legal and governance requirements apply to the final use case?

## Key product learnings

- AI-first strategy begins by reframing the user problem, not adding GenAI to
  an existing screen.
- Documents can become evidence objects without becoming less important.
- Trust, explainability, and auditability can be part of the value
  proposition.
- A decision-support product must design uncertainty, not hide it.
- Human approval is a product boundary, not a fallback message.
- Model routing is both an experience decision and an economic decision.
- A compelling strategic direction still needs falsification criteria.
- Product roadmaps should follow validated risk, not AI capability novelty.

## What this case demonstrates

- strategic reframing of an established B2B SaaS category;
- hypothesis-driven AI product discovery;
- product design for a regulated workflow context;
- evidence-grounded and human-controlled AI architecture;
- evaluation and governance designed alongside the experience;
- economic reasoning about model use and workflow value;
- translation from strategy into a prototype brief and proposed roadmap;
- clear separation between researched context, assumptions, proposals, and
  validated facts.

## Status

| Element | Status |
|---|---|
| Public market and product research | **RESEARCHED** |
| Document-to-decision thesis | **HYPOTHESIZED** |
| AI-first experience | **PROPOSED** |
| Prototype experiment | **DESIGNED** |
| Evaluation and governance approach | **DESIGNED** |
| Economics and routing | **ASSUMPTION-BASED** |
| Customer validation | **NOT CLAIMED** |
| Company implementation or production deployment | **NOT CLAIMED** |
