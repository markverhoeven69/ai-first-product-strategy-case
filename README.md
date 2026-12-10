# From Document Management to Decision Management

<img src="assets/cover.png" width="100%" alt="Case 03 cover: AI-first B2B SaaS Product Strategy, from documents to evidence-grounded decisions. Documents feed an evidence layer that passes a review gate before decision support. Recruitment case, proposal.">

### AI-first B2B SaaS product strategy

**Portfolio case:** 03 of 5
**Case type:** Independent recruitment case study
**My role:** Individual author of the discovery, strategy and recommendation
**Status:** Proposed strategy. Desk research and a clickable prototype of the proposed workflow; not validated with customers and not implemented.
**Context:** A document-management SaaS provider in regulated financial services, in a European market (anonymised)

---

## 1. Executive summary

| | |
|---|---|
| **Challenge** | When AI can understand the evidence inside documents, where does product value move for a document-centric B2B SaaS provider in a regulated market? |
| **My contribution** | I carried out the desk research, framed the thesis, compared three strategic options, designed governance and a validation plan, and built a clickable prototype of the proposed workflow. |
| **Key decisions** | Decision management as the long-term direction; an **evidence workspace** as the first, conditional bet; **fund validation before engineering**, judged against kill signals and thresholds registered before the validation sessions. |
| **Rationale** | AI extraction alone is likely to commoditise. Trust, source attribution and auditability are harder to copy and matter most to regulated customers. |
| **Proposed value** | Less effort to assemble complete, audit-ready evidence; visible gaps; unambiguous human accountability. |
| **Evidence status** | Researched and designed. No interviews, user tests or customer validation. Nothing implemented. |

## 2. Context and my role

I developed this case independently during a selection process for a senior AI
product management role. It is based on public desk research and my own
reasoning, and does not represent the company's internal strategy or roadmap.

## 3. Business problem and desired outcomes

In document-heavy, regulated workflows, much of the effort goes into finding
information across documents, checking that evidence is complete, connecting it
to policy, spotting contradictions and preparing a decision that someone else
must account for.

Faster search or extraction helps, but may not change the highest-value part:
**reaching a decision that is evidence-based, explainable and auditable.** My
thesis: documents remain essential, but increasingly act as **evidence objects**
inside a decision process. Desk research supported this: administrative
overhead, a shift towards continuous monitoring and supervisory pressure reaching
the mid-market all point from storage towards evidence preparation. See
[market and competitive context](docs/market-and-competitive-context.md).

## 4. Users and stakeholders

Compliance wants source-linked evidence and human sign-off, and fears black-box
outputs. Operations wants faster evidence assembly without extra clicks. IT
wants bounded scope and clear evaluation gates. Executives want a
differentiated bet without unvalidated costs. Customer success needs clear AI
limitations. These tensions shape the recommendation; see
[stakeholder trade-offs](docs/stakeholder-tradeoffs.md).

## 5. Strategic options and trade-offs

| Option | Description | Assessment |
|---|---|---|
| **A: AI-enhanced document management** | AI assistance on existing storage and retrieval | Foundation; low risk, but likely to commoditise |
| **B: Evidence workspace** | Documents, extracted facts, gaps and human approval in one case view | **Conditional lead.** Differentiates on trust and auditability |
| **C: Decision preparation** | Readiness assessments and drafted rationale | Long-term direction; deferred. Risk of being read as an AI decision |

The core trade-off is **trust-first versus automation-first**. Trust-first adds
an approval step, but gives stronger regulatory defensibility, a narrower
engineering scope, clearer learning signals and keeps Option C open as a later
upsell. See [options and recommendation](docs/options-and-recommendation.md).

## 6. Product recommendation

```mermaid
flowchart LR
    A["Desk research<br/>directional only"] --> B["Clickable prototype<br/>workflow concept, not demand"]
    B --> C["Fund validation<br/>moderated sessions"]
    C --> D{"Kill signals<br/>dominate?"}
    D -->|"Yes"| E["Hold: strengthen the<br/>existing platform path"]
    D -->|"No, wedge engages"| F["Narrow pilot build<br/>attribution · completeness · human approval"]
    F --> G["Later phases<br/>readiness signal · audit trail"]

    classDef human fill:#83CFD2,stroke:#10283B,color:#10283B;
    classDef gate fill:#FFFFFF,stroke:#10283B,color:#10283B;
    class C,F human;
    class D gate;
```

- **Fund now:** moderated sessions on the prototype, reviewed against
  proposed thresholds registered before the sessions, ending in a go / narrow / hold decision with
  Product and Compliance.
- **Fund only if validation is positive:** a narrow pilot covering
  classification, extraction, **source attribution**, **completeness
  checking** and a **human approval gate**.
- **Do not fund yet:** full MVP engineering, readiness signals, registry
  integrations, automated escalation, or any pricing or ROI claim.

A clickable prototype was built for the case and shows the full workflow: case
overview, evidence workspace, completeness panel and approval gate. It is
publicly reachable but deliberately not linked from this anonymised portfolio.
It demonstrates the proposed workflow and interaction concept; it does not establish technical ML feasibility, production readiness, customer demand or product-market fit. The phased delivery
plan, architecture outline and governance requirements are in
[architecture, delivery and prototype exploration](docs/architecture-and-delivery.md).

## 7. Data & AI considerations

- **Evidence grounding:** every material conclusion traces to a source; facts,
  interpretations and unknowns stay distinct.
- **Layered evaluation:** deterministic checks, model evaluation, expert review
  and human-behaviour measures, rather than one "accuracy" number.
- **Model routing as an economic decision:** the unit is cost per safely
  completed workflow, not cost per token.

See [discovery and strategy](docs/discovery-and-strategy.md) and
[evaluation and guardrails](docs/evaluation-and-guardrails.md).

## 8. Governance and risks

AI may organise evidence and prepare a case, but **never makes the final
regulated decision**. Material conclusions need citations, overrides need a
reason, and human review must be meaningful, not a rubber stamp.

| Risk | Mitigation |
|---|---|
| The recommendation is read as validated, or "proceed" as "build" | Fund validation by default; a separate gate before engineering |
| Workspace confused with automated decisions | Defer the readiness signal; careful language |
| Governance friction lowers adoption | Treat approval friction as a kill signal; redesign the gate rather than remove it |

## 9. Roadmap and success metrics

| Phase | Scope | Gate |
|---|---|---|
| **Validate** | 5–8 moderated sessions (qualitative learning) | Kill and success signals registered before the sessions |
| **Pilot build** | Attribution, completeness, human approval | Directionally positive validation |
| **Expand** | Readiness signal, audit trail, export | Attribution and completeness proven valuable |
| **Later** | Decision preparation (Option C) | Separately validated |

**Proposed metrics** (no baselines; illustrative thresholds only): attribution
usage, gap detection, approval completion, override rate and time to review.
**Kill signals** include users wanting only better search, distrusting source
links, or expecting the AI to approve cases. See the
[validation plan](docs/validation-plan.md).

## 10. Evidence and validation status

| Element | Status |
|---|---|
| Market, compliance and competitor research | **Researched** (public sources; directional) |
| Document-to-decision thesis; options; recommendation | **Proposed** |
| Workflow and interaction concept in a clickable prototype | **Built** for the case; deliberately not linked here. Concept only: not ML feasibility, production readiness, demand or product-market fit |
| Evaluation, governance, validation plan, thresholds | **Designed** |
| Economics and routing | **Assumption-based** |
| Interviews, user testing, evaluation runs | **Not done** |
| Customer validation, willingness to pay, implementation | **Not claimed** |

## 11. Key learnings and next steps

- AI-first strategy starts by reframing the user problem, not by adding GenAI
  to an existing screen.
- A compelling direction still needs a narrow, testable first bet.
- A clickable prototype demonstrates a **workflow concept**, not ML feasibility or **demand**.
- Register kill signals and thresholds before running sessions.
- Human approval is a product boundary, not a fallback message.

**If pursued,** the first step would be the moderated validation sessions.

---

**Supporting documents:**
[Discovery and strategy](docs/discovery-and-strategy.md) ·
[Market and competitive context](docs/market-and-competitive-context.md) ·
[Options and recommendation](docs/options-and-recommendation.md) ·
[Stakeholder trade-offs](docs/stakeholder-tradeoffs.md) ·
[Architecture, delivery and prototype exploration](docs/architecture-and-delivery.md) ·
[Validation plan](docs/validation-plan.md) ·
[Evaluation and guardrails](docs/evaluation-and-guardrails.md)

**Confidentiality:** the company, its products, the market and the regulatory
specifics are anonymised. The original case materials are not published, and
the original prototype and video are deliberately not linked.

Part of the [portfolio of Mark Verhoeven](https://github.com/markverhoeven69).

[← Previous: 02 AI Job Agent](https://github.com/markverhoeven69/ai-job-agent-case-study) · [Portfolio overview](https://github.com/markverhoeven69/markverhoeven69) · [Next: 04 Business Architecture & Integration →](https://github.com/markverhoeven69/digital-architecture-integration-case)
