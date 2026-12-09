# Options and Recommendation

> Part of [From Document Management to Decision Management](../README.md).
> Status: a conditional recommendation from a recruitment case. Based on
> directional desk research and a clickable prototype; **no interviews, user
> tests, evaluation runs or telemetry were completed.**

## Three strategic options

| Option | What it means | Strengths | Risks |
|---|---|---|---|
| **A: AI-enhanced document management** | AI assistance added to existing capture, storage and retrieval | Builds on the existing platform; low delivery risk | AI extraction alone is likely to become a commodity |
| **B: Evidence workspace** | One case view linking documents, extracted facts, source attribution, completeness gaps and human approval | Differentiates on trust and auditability; testable with a narrow scope | Must prove analysts value attribution and completeness enough to change their workflow |
| **C: Decision preparation** | Readiness assessments and drafted rationale for the human decision | Highest potential value | Easily read as an AI decision; too early to build or claim |

**Conditional lead: Option B**, with Option A as the foundation and Option C as
a possible later upsell, only if validated.

> Decision management remains the long-term direction. Evidence preparation is
> the first, testable wedge.

## Decision required now

| Choice | Description | Recommendation |
|---|---|---|
| **Fund validation** | Moderated sessions on the prototype, review against proposed thresholds registered before the sessions, update the assumption ledger, gate engineering | **Recommended.** Low cost, high learning |
| **Fund MVP engineering** | Start a broad multi-capability build | **Not recommended.** Evidence is insufficient; high risk of over-building |

## Phased scope

| Capability | Phase |
|---|---|
| Document classification, field extraction | Pilot build |
| **Source attribution** | Pilot build: core learning wedge |
| **Completeness checking** | Pilot build: core learning wedge |
| Human approval gate | Pilot build |
| Readiness signal, audit trail, export | Later, after attribution and completeness show value |
| Duplicate detection, case summarisation, cross-document consistency, drafted rationale | Deferred |
| Automated escalation, external registry integrations | Deferred |
| Pricing or ROI claims | Not until willingness to pay is evidenced |

## Decision logic

| Condition after validation | Action |
|---|---|
| Users only want better search, or ignore or distrust source links | **Hold** engineering; strengthen the existing platform path |
| Attribution and completeness are used and valued | Approve the narrow pilot build |
| Mixed signals | **Narrow:** run more sessions or test one capability only |
| Model evaluation fails minimum quality on extraction tasks | Block any production path |
| Sales asks for drafted rationale | Separate Option C track, not the first build |

## Key risks

| Risk | Mitigation |
|---|---|
| The recommendation is read as validated | Default to funding validation; explicit evidence tiers |
| "Proceed" is heard as "build" | A separate decision gate before engineering |
| Option B confused with Option C | Defer the readiness signal to a later phase |
| Extraction becomes a commodity | Test differentiation on attribution and auditability |
| Governance friction lowers adoption | Treat approval friction as a kill signal; redesign the gate rather than remove it |
| Synthetic prototype data flatters results | Probe realistic, messy cases in debriefs |
