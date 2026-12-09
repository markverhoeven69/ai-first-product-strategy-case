# Validation Plan

> Part of [From Document Management to Decision Management](../README.md).
> Status: **designed, not run.** No sessions took place and no baselines
> exist. All thresholds are illustrative, pre-registered hypotheses, not
> targets or results.

## Approach

- **5–8 moderated sessions** with analysts, using a clickable prototype that
  walks through one synthetic case.
- Combine qualitative observation with simple product events, where these can
  be instrumented.
- Review the results against pre-registered kill and success signals, then
  make a **go / narrow / hold** decision with Product and Compliance.

The prototype demonstrates that the workflow and governance can be made
tangible (**feasibility**). It cannot show that analysts or buyers want it
(**demand**).

## Kill signals

| Signal | What it would suggest |
|---|---|
| Users only want better search or a folder view | Evidence preparation is not valued; strengthen the existing platform path |
| Source links are ignored or distrusted | The attribution investment is at risk |
| The completeness panel is confusing or redundant | Revisit gap checking |
| Users expect the AI to approve or reject cases | A mismatch with the governance contract, or the wrong segment |
| Approval feels bureaucratic or becomes a rubber stamp | Governance friction; redesign, don't remove |
| Readiness language is mistaken for a final decision | Simplify or defer the readiness signal |
| The audit trail is not understandable | Audit design needs rework |
| Confidence indicators are ignored | Defer confidence-based escalation; keep mandatory review |
| The scenario is not credible for the segment | Reframe for a different segment |

## Proposed product metrics

| Metric | Definition | What it tests |
|---|---|---|
| Source-attribution usage | Share of sessions with at least one source link opened | Whether attribution drives trust |
| Completeness-gap detection | Share of sessions where the gap view is opened before approval | Whether gap checking is adopted |
| Human-approval completion | Share of started reviews that are submitted | Governance friction |
| Override rate | Share of submitted reviews that override the AI | Reliability, and rubber-stamping if very low |
| Time to review | Median time from opening a case to submitting the review | Efficiency, once a baseline exists |

## Illustrative decision bands

| Signal | Illustrative band | If outside the band |
|---|---|---|
| Source-attribution usage | ≥ 50% of sessions | Attribution may not drive trust |
| Completeness-gap detection | ≥ 60% of sessions | The gap view may be skipped |
| Human-approval completion | ≥ 70% of sessions reaching approval | Friction or confusion |
| Override rate | 15–45% of submitted reviews | Below 10% may mean rubber-stamping; above 60% may mean low trust in extraction |
| Overrides with a reason | 100% | A governance gap |

A single metric below its band does not kill the direction. **The pattern of
signals matters**, read together with the qualitative kill signals.
