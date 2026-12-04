# Weekly research plan

**Week06** · 21–27 Dec 2026 · Holiday / Self-directed Research

Independent study for the [Week10 consolidated review](../week10/). No supervisor meeting this week.

## Weekly objectives

Explain the expected-version check and classify a zero-row update. Explain why the baseline still protects its shared financial invariants and why higher contention can raise retry cost.

## Relevant existing implementation

Groups B and D read both account versions before writing. All four groups use conditional relative writes and update accounts in ascending ID order. The retry unit is the entire pre-commit transaction.

## Required reading

[Week03 OCC evidence](../../docs/week03/Day03/03_OCC实现与验证_CN.txt), [v1.2 experiment protocol, shared SQL](../../docs/week02/v1.2/Day04/04_实验协议与实施计划_CN.txt), and the accompanying [OCC report](02_Optimistic_Concurrency_Control_EN.docx).

## Source code references

[TransferService, retry and versioned writes](../../src/Capstone.Postgres/TransferService.cs#L148-L245), [TransferPolicy](../../src/Capstone.Core/TransferPolicy.cs), [T8/T9](../../tests/Capstone.IntegrationTests/VersionValidationTests.cs).

## Learning activities

1. Trace two concurrent debits against the same starting row. Mark when PostgreSQL waits and when the second update checks the current tuple.
2. Follow a second-account version change through rollback and a fresh retry. Sketch the differences between A/B and C/D.
3. Read the W1-low and W1-high retry and P95 evidence. Write two sentences distinguishing a measured policy cost from an unmeasured component cause.

## Evidence to review

[Formal statistics and figures](../../docs/week04/Day04/) and the T8/T9 test bodies. Contrast version conflicts per transaction attempt with retries per dispatched intent.

## Self-assessment questions

1. Why does an OCC-enabled update still use PostgreSQL row locks?
2. Which current-row conditions yield rejection, conflict or unresolved predicate?
3. Why is a lower duplicate count in one scenario insufficient evidence that OCC implements idempotency?

## Actual progress to be recorded

Complete after the work takes place.

| Field | Student record |
|---|---|
| Date and time spent | |
| Sources read and walkthrough or verification performed | |
| Evidence link or notes | |
| What I can explain and what I still need to check | |
| Question to take to Week10 | |
