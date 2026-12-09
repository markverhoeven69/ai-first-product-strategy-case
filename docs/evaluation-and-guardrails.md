# Evaluation and Guardrails

## Why evaluation is part of product design

In a document-heavy decision workflow, fluent output is not enough. A useful
system must identify the right evidence, preserve missing information, show
where conclusions came from, express uncertainty, and support appropriate
human decisions.

Evaluation therefore begins with the product contract, not with a generic
model benchmark.

## Proposed reliability contract

The system would be evaluated across separate capabilities:

| Capability | Product question | Example evaluation |
|---|---|---|
| **Classification** | Was the document or evidence type identified correctly? | Labelled representative documents |
| **Extraction** | Were material facts captured without invention? | Field-level precision and recall |
| **Completeness** | Were missing requirements detected? | Known-complete and known-incomplete cases |
| **Contradiction detection** | Were conflicting facts surfaced? | Curated contradiction scenarios |
| **Grounding** | Does each material conclusion cite supporting evidence? | Citation validity and support review |
| **Decision preparation** | Is the proposed assessment useful and appropriately bounded? | Expert comparison and structured review |
| **Calibration** | Does confidence correspond to observed quality? | Reliability by confidence band |
| **Human interaction** | Do people accept, challenge, and override appropriately? | Usability studies and decision logs |
| **Auditability** | Can the final decision be reconstructed? | Trace completeness review |

No single “accuracy” metric can represent all of these capabilities.

## Golden dataset design

A representative evaluation set should include:

- straightforward complete cases;
- incomplete cases;
- conflicting evidence;
- ambiguous or poor-quality documents;
- unsupported conclusions;
- low-confidence cases;
- edge cases across relevant customer workflows;
- examples where the correct behaviour is to abstain or escalate.

Each case should contain:

- expected evidence;
- known missing information;
- acceptable and unacceptable conclusions;
- required source references;
- expected confidence range;
- expected human-control behaviour;
- severity if the system is wrong.

The dataset should be reviewed by appropriate domain experts before it is used
as a release gate.

## Evaluation layers

### 1. Deterministic tests

Use deterministic checks for behaviour that should always hold:

- required fields are present;
- every material conclusion has a valid source reference;
- missing information is not represented as present;
- low-confidence output cannot bypass human review;
- final external actions require explicit human approval;
- audit events are complete;
- sensitive data does not leak into unsupported contexts.

### 2. Model evaluation

Evaluate probabilistic tasks on representative cases:

- extraction precision and recall;
- unsupported-claim rate;
- contradiction detection;
- completeness detection;
- rationale quality;
- confidence calibration;
- robustness to document variation.

### 3. Expert review

Domain experts should assess whether:

- the system selected material evidence;
- conclusions are reasonable and bounded;
- uncertainty is appropriate;
- omissions could change the human decision;
- the result reduces work without weakening accountability.

### 4. Human behaviour

Measure whether users:

- inspect citations;
- challenge low-confidence output;
- override incorrect assessments;
- avoid over-reliance;
- understand who owns the final decision;
- save time after verification and correction are included.

## Metrics and thresholds

The original case proposed numeric targets. Those were design targets, not
measured results.

Production thresholds should be defined only after:

1. selecting representative workflows;
2. agreeing on error severity;
3. creating reviewed evaluation cases;
4. establishing a human baseline;
5. measuring model and workflow performance;
6. deciding which failures must block release.

High-impact errors should not be averaged away by strong performance on easy
cases.

## Confidence and uncertainty

Confidence should help users decide how to interact with the product, not make
the interface look precise.

A useful confidence design should show:

- which evidence supports the assessment;
- which information is missing;
- where sources conflict;
- which parts are inferred;
- what could change the conclusion;
- when escalation is required.

Confidence calibration should be tested empirically. A numerical confidence
score is not useful if users cannot understand or act on it.

## Human-in-the-loop architecture

The proposed autonomy boundary is:

| Action | AI role | Human role |
|---|---|---|
| Organise and classify evidence | Assist | Review exceptions |
| Extract facts | Propose | Verify material or low-confidence facts |
| Detect missing or conflicting information | Flag | Resolve |
| Prepare a decision-readiness assessment | Draft | Inspect and challenge |
| Explain supporting rationale | Provide citations and reasoning | Judge sufficiency |
| Make the final regulated decision | Not authorised | Decide |
| Trigger consequential external action | Not authorised | Explicitly approve and execute |

Human review must be meaningful. If users routinely approve outputs without
inspection, the workflow has created automation bias rather than responsible
oversight.

## Guardrail model

### Evidence grounding

- Every material conclusion must trace to a source.
- The product should distinguish extracted fact, interpretation, and unknown.
- Unsupported conclusions should fail or be clearly excluded.
- Source quality and recency should remain visible where relevant.

### Abstention and escalation

The product should abstain or escalate when:

- required evidence is missing;
- sources conflict;
- extraction confidence is insufficient;
- the requested action exceeds the approved autonomy boundary;
- the case has unusually high impact or ambiguity;
- the system detects a pattern outside its evaluated scope.

### Human override

Users need to:

- inspect sources;
- correct extracted evidence;
- request additional information;
- override the assessment;
- record a reason;
- escalate to another reviewer.

Overrides are evaluation signals, not automatically correct training labels.
Repeated patterns should be reviewed before changing prompts, models, or
policy.

### Auditability

The system should preserve:

- the source evidence available at decision time;
- model and rule outputs;
- confidence and uncertainty;
- human corrections;
- the final human decision;
- the reason for overrides;
- the version of relevant product policy.

### Privacy and data boundaries

Before implementation, the team would need to define:

- permitted data use;
- retention and deletion;
- access controls;
- data residency;
- model-provider boundaries;
- whether data can be used for training;
- redaction and minimisation;
- incident response;
- applicable contractual and legal requirements.

These requirements depend on the actual workflow and jurisdiction. This case
does not claim a completed legal assessment or a specific regulatory
classification.

## Graceful failure

A trustworthy product needs useful behaviour when AI is unavailable or
uncertain:

- preserve document access and deterministic workflow steps;
- show that AI analysis is unavailable rather than fabricate a result;
- allow manual review;
- retain source evidence;
- retry only appropriate transient failures;
- avoid interpreting missing output as a negative decision;
- log failures for later evaluation.

## Release approach

### Phase 1 — Concept validation

Test whether users understand decision readiness, evidence traceability, and
the human-control model using mocked outputs.

### Phase 2 — Offline evaluation

Test extraction, completeness, grounding, and uncertainty on a reviewed
dataset without affecting live decisions.

### Phase 3 — Shadow mode

Run the system alongside the existing workflow. Compare outputs with expert
decisions without exposing recommendations to end users.

### Phase 4 — Assisted use

Expose the experience to a limited group with mandatory review, monitoring,
and rollback controls.

### Phase 5 — Controlled expansion

Expand only when evaluation and human behaviour meet workflow-specific release
criteria.

This roadmap is proposed. It was not implemented as part of the case.

## Governance as a product capability

Trust can create user and business value when it is visible in the experience:

- citations reduce verification cost;
- uncertainty helps users allocate attention;
- auditability supports review;
- explicit autonomy boundaries clarify accountability;
- evaluation gates reduce unsafe releases;
- controlled feedback supports improvement without silent behaviour changes.

The strongest product opportunity is not autonomous decision-making. It is a
system that helps experts reach decisions with better-organised evidence,
clearer uncertainty, and less avoidable effort.

## Claims intentionally not made

- The proposed product was implemented or deployed.
- The company used as context adopted the strategy.
- Customers validated the direction.
- Numeric quality targets were achieved.
- The economics or routing assumptions were proven.
- The system meets a particular legal or regulatory classification.
- AI can replace accountable human decision-makers.
