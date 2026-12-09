# Discovery and Strategy

## Case framing

This case explored a strategic question for a document-centric B2B SaaS
context:

> When AI can interpret evidence inside documents, where should product value
> move next?

It was developed during a real Senior AI Product Manager selection process
using public research and independent product reasoning. It was not
commissioned by the company used as context, and it does not represent that
company's internal strategy or an implemented roadmap.

## The reframing

The starting category is document management:

- capture;
- storage;
- retrieval;
- classification;
- extraction;
- workflow routing.

These remain useful capabilities. The strategic hypothesis is that they may
become foundations for a higher-value product:

> **Decision management: helping users determine whether available evidence is
> sufficient, understand why, and prepare an auditable human decision.**

The transition is not “documents become irrelevant.” In regulated workflows,
documents remain essential records. Their role changes from passive files to
traceable evidence within a decision process.

## What was researched

The case used public information to frame:

- the existing document and workflow category;
- changing AI capabilities;
- competitive patterns;
- platform and vendor risks;
- regulatory and trust constraints;
- potential customer and business value.

This research informed hypotheses. It did not establish customer demand,
market size, willingness to pay, or implementation feasibility as validated
facts.

## Discovery model

The discovery process separated five layers:

| Layer | Question | Evidence required |
|---|---|---|
| **Problem** | Where do users spend effort or experience risk today? | Interviews, workflow observation, operational data |
| **Value shift** | What becomes possible because AI can interpret unstructured evidence? | Prototype testing and task comparison |
| **Trust** | What must users see before relying on the output? | Usability research, override behaviour, expert review |
| **Economics** | Does the value justify AI and review costs? | Usage data, cost telemetry, pricing research |
| **Adoption** | Can the new experience fit existing responsibilities and controls? | Buying-process and workflow validation |

## Key hypotheses

### H1 — Decision readiness is more valuable than faster document handling

**Hypothesis:** Users will value knowing whether a case is ready for decision
more than another improvement in document search or extraction.

**Evidence needed:**

- users recognise the decision-readiness concept;
- they can identify a current workflow where it would help;
- it reduces review effort or uncertainty;
- value remains after accounting for verification work.

**Falsification signal:** Users consistently prefer narrower
document-processing improvements.

### H2 — Evidence traceability is necessary for trust

**Hypothesis:** Users will not rely on material AI conclusions unless they can
inspect the underlying source evidence.

**Evidence needed:**

- users open and use citations during review;
- citations improve error detection or confidence;
- traceability does not create excessive interaction cost.

**Falsification signal:** Citations do not affect decisions, or the experience
makes verification slower than the current process.

### H3 — Explicit uncertainty improves decision quality

**Hypothesis:** Showing missing evidence, contradictions, and confidence will
lead to better-calibrated human use than presenting one definitive answer.

**Evidence needed:**

- low-confidence outputs are challenged more often;
- high-confidence outputs are not accepted blindly;
- users understand why a case is uncertain;
- escalation behaviour matches risk.

**Falsification signal:** Confidence signals confuse users or create false
reassurance.

### H4 — Human-controlled AI can support high-impact workflows

**Hypothesis:** AI can prepare a regulated decision while the human retains
authority and accountability.

**Evidence needed:**

- reviewers can inspect, override, and document decisions;
- responsibility remains unambiguous;
- the AI reduces preparation effort without increasing material errors;
- governance and audit requirements can be satisfied.

**Falsification signal:** Review becomes ceremonial, accountability becomes
unclear, or the cost of safe oversight removes the value.

### H5 — Decision support can support differentiated pricing

**Hypothesis:** Customers may pay for reduced decision effort and improved
auditability rather than for model usage or document volume alone.

**Evidence needed:**

- clear economic value in saved expert time or reduced rework;
- willingness to pay beyond existing workflow functionality;
- viable cost per completed workflow;
- a buyer who owns both the problem and budget.

**Falsification signal:** Value is perceived as an included feature rather
than a differentiated product capability.

## Proposed experience

The proposed experience was deliberately narrow:

1. Ingest the documents and workflow context.
2. Extract evidence with source references.
3. Identify missing or contradictory information.
4. Show a structured evidence view.
5. Prepare a decision-readiness assessment.
6. Expose confidence, uncertainty, and rationale.
7. Ask the human to confirm, override, request more information, or escalate.
8. Preserve the evidence and decision trail.

The first prototype experiment would test whether users understand and trust
this flow. It would not attempt to automate an entire regulated process.

## Prototype strategy

The case produced a prototype brief and a clickable prototype, not a production system.
The concept focused on three views:

- intake and missing-information signals;
- evidence and source traceability;
- decision readiness with confidence and human controls.

Mocked AI output would be sufficient for the first discovery test because the
highest-risk assumption is product comprehension and trust, not model
integration.

### Initial research questions

- Can users explain what “decision ready” means after seeing the concept?
- Can they identify why the system reached its assessment?
- Do they notice missing and contradictory evidence?
- When do they accept, challenge, or override the output?
- Does the experience reduce effort compared with the current workflow?
- Which part creates enough value to justify further investment?

## Prioritisation logic

The roadmap should follow risk:

1. Validate the user problem and decision-readiness concept.
2. Validate evidence traceability and human-control behaviour.
3. Benchmark extraction, completeness, and grounding.
4. Validate integration into the real workflow.
5. Measure workflow value and operating cost.
6. Expand use cases only after the trust contract works.

This avoids investing in broad autonomous capabilities before the core
decision-support value is demonstrated.

## Product economics

The case treated model choice as a product decision rather than a technical
default.

### Routing hypothesis

Use the least expensive reliable method for each task:

- deterministic logic for explicit checks;
- lower-cost models for classification and extraction where quality permits;
- stronger reasoning models for ambiguous, higher-value analysis;
- human review for consequential decisions and low-confidence cases.

The original routing mix and cost figures were estimates. They should be
validated with representative workflows and actual telemetry.

### Economic unit

The useful economic unit is not “cost per token.” It is:

> **Cost per safely completed workflow relative to user and business value.**

That calculation should include:

- model inference;
- retrieval and infrastructure;
- human review;
- exception handling;
- rework from errors;
- audit and governance overhead;
- time saved for expert users.

## Decision framework

The strategic direction should proceed only if the evidence supports all four
dimensions:

| Dimension | Proceed when |
|---|---|
| **Desirability** | Users value decision readiness and can use it appropriately |
| **Feasibility** | Evidence extraction and grounding meet task-specific thresholds |
| **Viability** | Workflow value exceeds AI, review, and operating costs |
| **Responsibility** | Human control, auditability, privacy, and governance are workable |

Failure in one dimension should change the product direction, not be hidden by
success in another.

## What remains hypothetical

- customer demand for the proposed value proposition;
- willingness to pay;
- quantified market opportunity;
- target accuracy and reliability;
- legal or regulatory classification;
- model-routing performance;
- cost and margin assumptions;
- workflow integration;
- adoption by the company used as context;
- production deployment.
