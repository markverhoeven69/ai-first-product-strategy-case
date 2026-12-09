# Validation Plan

> Part of [From Document Management to Decision Management](../README.md).
> Status: **designed, not run.** No sessions took place and no baselines
> exist. All thresholds are illustrative hypotheses, proposed to be
> registered before the validation sessions; they are not targets or results.

## Approach

- **5–8 moderated sessions** with analysts, using a clickable prototype that
  walks through one synthetic case. This gives **qualitative learning** about
  comprehension, trust and friction. It does not give statistically robust
  performance estimates; percentages below are read as patterns across a small
  number of sessions, not as rates.
- Combine qualitative observation with simple product events, where these can
  be instrumented.
- Review the results against kill and success signals registered before the
  sessions, then make a **go / narrow / hold** decision with Product and
  Compliance.

The prototype demonstrates the proposed workflow and interaction concept. It
does not establish technical ML feasibility, production readiness, customer
demand or product-market fit.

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
| Source-link use | Share of sessions with at least one source link opened | Whether attribution is *used*. Opening a link is behaviour, **not trust** |
| Trust in attribution | Observed verification behaviour plus the participant's own rating and explanation (post-task question) | Whether attribution actually *increases confidence* in the evidence |
| Completeness-panel use | Share of sessions where the completeness panel is opened before approval | Whether the panel is *noticed and used* |
| Missing-evidence identification | Share of seeded gaps in the synthetic case that the participant correctly identifies before approval | Whether gap checking *works*: opening the panel is not the same as finding the gap |
| Human-approval completion | Share of started reviews that are submitted | Governance friction |
| Override rate | Share of submitted reviews that override the AI | Reliability, and rubber-stamping if very low |
| Time to review | Median time from opening a case to submitting the review | Efficiency, once a baseline exists |

## Illustrative decision bands

| Signal | Illustrative band | If outside the band |
|---|---|---|
| Source-link use | ≥ 50% of sessions | Attribution may be ignored |
| Trust in attribution | Most participants rate source links as increasing confidence | Attribution may not drive trust |
| Completeness-panel use | ≥ 60% of sessions | The panel may be skipped |
| Missing-evidence identification | Most seeded gaps identified | Gap checking may not work as designed |
| Human-approval completion | ≥ 70% of sessions reaching approval | Friction or confusion |
| Override rate | 15–45% of submitted reviews | Below 10% may mean rubber-stamping; above 60% may mean low trust in extraction |
| Overrides with a reason | 100% | A governance gap |

A single metric below its band does not kill the direction. **The pattern of
signals matters**, read together with the qualitative kill signals.
