# Stakeholder Trade-offs

> Part of [From Document Management to Decision Management](../README.md).
> Status: trade-offs framed from desk research and the conditional strategy.
> **No stakeholder sign-off or validation took place.**

## Balancing principle

> **Optimise first for trust, explainability and auditability, then expand
> automation.**

This accepts slower initial throughput in exchange for a defensible
human-in-the-loop workflow.

## What each stakeholder gains and gives up in the first build

| Stakeholder | Gains | Gives up (for now) |
|---|---|---|
| **Compliance** | Mandatory human approval; attribution on extracted fields; an audit log of AI and human actions; readiness only as a suggestion | Fully automated case completion; autonomous escalation; cross-document consistency checks |
| **Operations and analysts** | Pre-classified documents; extracted fields with source verification; a gap panel highlighting missing evidence; one case view with less context switching | Bulk processing; auto-summarised case narratives; duplicate detection; one-click "complete" without review |
| **IT and engineering** | A narrow, gated scope with explicit non-goals; reuse of the existing platform; evaluation gates before release | Full enterprise multi-tenancy in the first phase; advanced reasoning features; production SLAs |
| **Executives** | A coherent, differentiated story; a prototype for customer conversations; measurable learning before major investment | Revenue or willingness-to-pay claims; "fully automated" positioning; a broad launch before segment fit is known |
| **Customer success** | A synthetic demo case for training; explicit AI labels and limitations; an audit preview | A per-segment checklist library; a final audit-export format |

## Trust-first versus automation-first

| Dimension | Trust-first (recommended) | Automation-first |
|---|---|---|
| Time to first review | Moderate: a human gate is required | Faster, with higher risk |
| Regulatory defensibility | Higher: attribution, audit, approval | Lower: black-box risk |
| Engineering complexity | Lower: narrow tasks | Higher: advanced reasoning and escalation |
| Differentiation | Attribution and audit workflow | Speed only; commodity risk |
| Adoption friction | The approval step may feel heavy | Compliance may block adoption |
| Learning clarity | Clear signals per capability | Confounded by automation |
| Path to decision preparation | Preserved as a later upsell | Blurred into the first release |
