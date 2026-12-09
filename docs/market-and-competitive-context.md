# Market and Competitive Context

> Part of [From Document Management to Decision Management](../README.md).
> Status: **desk research only.** The findings are candidate evidence, not validated conclusions. Figures from the source material that were not yet traced to primary sources are deliberately omitted. Vendors are described by category, not by name.

## Market signals

Desk research on regulated financial services pointed to five signals. No traceable public source is cited here, because the anonymisation-safe primary sources were not verified, so each signal is a **directional hypothesis** to test in buyer interviews, not an established fact.

| # | Signal | Why it matters for the product | Status |
|---|---|---|---|
| 1 | **Administrative overhead constrains capacity.** Compliance and advisory teams spend a large share of their time on documentation, against a background of labour shortages and accumulating regulation | Passive storage does not address the main constraint, which is time. Value lies in removing manual process steps | Directional hypothesis |
| 2 | **Knowledge sits in people, not workflows.** Compliance often depends on individual senior specialists rather than institutionalised, reproducible case files | Staff turnover can stall files and raise risk. Auditability needs software that builds case context reproducibly | Directional hypothesis |
| 3 | **From one-off intake to continuous monitoring.** Supervisory focus is shifting from one-time client acceptance towards ongoing review of whether a client's profile still matches the risk appetite | Systems built for one-time uploads may fall short; persistent review loops become relevant | Directional hypothesis |
| 4 | **High AI intent, governance uncertainty.** Appetite for AI in text-heavy extraction is high, but concerns about data leakage and black-box outputs slow adoption | Accuracy alone does not win acceptance. Output must be explainable to supervisors, so explainability is a product constraint | Directional hypothesis |
| 5 | **Supervisory pressure reaches the mid-market.** Scrutiny is no longer concentrated on large banks; mid-sized professional-services firms and financial service providers also face direct review | Supervisory risk may act as a purchase trigger. To be validated in buyer interviews | Directional hypothesis |

## Competitive landscape (by category)

| Category | Typical strength | Typical gap |
|---|---|---|
| **Enterprise client-lifecycle and onboarding suites** | Deep structured dossiers, rules-driven checklists, regulator-ready logs | Heavy implementation and consulting effort; misaligned with mid-market buyers |
| **Business-process and case-management platforms** | Orchestration across siloed systems; full case history | Long deployments; specialist engineering needed |
| **Identity verification and onboarding tools** | Fast document and identity checks at the point of intake | Thin ongoing case management; verification increasingly a commodity |
| **Risk-intelligence and screening platforms** | Data signals, alert handling, traceable risk rationales | Less focus on assembling unstructured document evidence into a case |
| **AI-native and agentic compliance tools** | Drafted case narratives and explicit confidence signals | Positioned mainly for very large institutions |

## What the landscape suggests

- **Linked evidence is becoming table stakes at the enterprise tier.** Mid-market buyers may need comparable linkage without enterprise implementation overhead.
- **Auditability is necessary but may not be a sufficient differentiator.** Most vendors claim compliance-grade logging, and buyers' ranking criteria are unknown.
- **White space may exist between extraction and decision preparation.** Few vendors in scope assemble multi-source, decision-ready case files for mid-market buyers.
- **Continuous monitoring is fragmented across categories.** That fragmentation creates an integration burden that a workspace layer could reduce.
- **Explainability positioning is emerging but uneven.** It matters for AI regulation readiness, but does not by itself validate any confidence-calibration approach.

## How this shaped the strategy

These signals support the reframing from **storage to evidence preparation and decision readiness**, and the choice of an **evidence workspace** as the first bet (Option B). They also make clear that extraction alone is a weak position. See [options and recommendation](options-and-recommendation.md).

## What remains open

- Buyer-ranked purchase criteria and willingness to pay.
- Whether supervisory pressure actually triggers purchases in the target segment.
- The depth of competitors' real deployments in the target market, beyond vendor claims.
