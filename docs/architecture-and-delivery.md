# Architecture, Delivery and Prototype Exploration

> Part of [From Document Management to Decision Management](../README.md).
> Status: **a proposed delivery outline, not a production architecture commitment.** No engineering kickoff took place, and no evaluation runs, telemetry or user validation were completed. Engineering is gated on positive [validation](validation-plan.md).

## Prototype exploration

A clickable prototype was built for the case to show the evidence-workspace workflow end to end with synthetic case documents. It is publicly reachable but deliberately not linked from this anonymised portfolio.

1. **Case overview:** a document list with classifications and case status.
2. **Evidence workspace:** a document preview next to extracted fields, each linked to its source passage.
3. **Completeness panel:** a checklist with the gaps made visible.
4. **Approval gate:** a human approves, or overrides with a reason. The AI never sets the outcome.

**What it was for:** testing whether the workflow and governance model are coherent, and preparing moderated validation sessions. It demonstrates the proposed workflow and interaction concept; it does not establish technical ML feasibility, production readiness, customer demand or product-market fit.

## Phased delivery

| Phase | Scope | Gate |
|---|---|---|
| **1 · Validation pilot build** | One case workflow with preloaded documents; classification; field extraction; **source attribution**; **completeness checklist**; human approval; AI-output labelling | Positive validation sessions; no kill signals |
| **1b · Trust extension** | Readiness or gap signal; audit trail; audit export preview; event instrumentation; production confidence display | Phase 1 proves attribution and completeness valuable |
| **2 · Hardening and configurability** | Upload; more document types; admin-configurable checklists with versioning; multiple cases; authentication and tenant isolation | Phase 1b adopted |
| **3 · Advanced reasoning (conditional)** | Summarisation; inconsistency flags; drafted risk rationale; automated escalation | Separate evaluation gates; out of the roadmap by default |

**Deliberately excluded from phase 1:** the readiness signal, audit UI, export, upload, external registry integrations, an analytics service, and multi-tenancy. Cutting scope to these essentials shortens the time to the first learning signal.

**Non-goals until validated:** autonomous compliance decisions, automated escalation, a full rebuild of the document-management platform, and a full MVP platform.

## Core flow and state model (phase 1)

```
Open case → review classifications → open documents →
verify extracted fields via source links → open completeness panel →
review gaps → human approval
```

**State model:** Open → AI processing → Ready for review → Pending approval → Reviewed. The case can only become *Reviewed* with a human approval record; an override needs a non-empty reason.

## Architecture outline

| Layer | Phase 1 components |
|---|---|
| **Experience** | Case overview · evidence workspace · completeness panel · approval gate · shared "AI-generated" label · source-passage highlighting |
| **Services** | Case service (state machine) · document service (storage and preview) · inference orchestrator (classify → extract → attribute → check completeness) · checklist rules engine · approval service |
| **Data** | Case · document · extracted field (with confidence and source passage) · checklist item · gap · approval. Later: readiness signal and audit entry |

**Scalability choices:**

- **Rules over model.** Checklist rules take precedence over any AI "complete" judgement.
- **Configurable checklists.** Templates and checklists are versioned, so the product can extend to new document types and obligations without code changes.
- **Audit hooks.** The orchestrator logs a model and tier on every inference from phase 1b, which supports cost routing and supervisory review.
- **Integration choice.** Whether to extend the existing document-management platform or build net-new storage is an explicit open architecture question.

## Governance requirements built into the design

| Requirement | Implementation |
|---|---|
| No case reaches *Reviewed* without human approval | State-machine guard and API rejection |
| Attribution visible on every extracted field | Source links required in the UI |
| Checklist rules override AI completeness claims | Rules-engine precedence |
| AI never sets the compliance outcome | Copy and state guards |
| Later: audit row per inference; prior AI output preserved on override; no bulk approval | Orchestrator hook; immutable audit payload; UI omission |

## Evaluation dependencies

| Capability | When | What must be evaluated |
|---|---|---|
| Classification, extraction, attribution | Before any production pilot | Accuracy and citation validity |
| Completeness checking | Phase 1 | Recall of missing documents |
| Readiness signal | Phase 1b | Calibration |
| Audit trail | Phase 1b | Completeness |

## Technical risks

| Risk | Mitigation |
|---|---|
| Source-passage alignment is fragile on complex PDF layouts | Golden test set; structured preview |
| Phase 1 grows too large | Hard exclusions above |
| The validation gate is skipped | Validation funded by default; engineering gated |
| Prototype mistaken for production | Treated as a UX reference only |
| Personal data in logs | Data-handling requirements before production |

## Open engineering questions

- Extend the existing document platform, or build net-new storage?
- Which preview approach gives the most accurate passage highlighting?
- When to add upload?
- Which audit export format?
- How to integrate authentication?
