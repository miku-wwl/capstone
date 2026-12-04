# Weekly research plan

**Week08** · 4–10 Jan 2027 · Holiday / Self-directed Research

Independent study for the [Week10 consolidated review](../week10/). No supervisor meeting this week.

## Weekly objectives

Separate financial, request and client receipt assertions. Use the failure location to explain what each test can establish.

## Relevant existing implementation

The independent auditor reconstructs both accounting sides and ties client receipts to expected transfer effects. The harness controls transaction timing and injects faults at explicit layers.

## Required reading

Read [P15 WriteCheck](../LITERATURE_GUIDE.md#p15), PDF pp. 2–3 and 6–9, for the final-state oracle and its coverage. Revisit [P07 Flux](../LITERATURE_GUIDE.md#p07), pp. 6–7 and 12, for observable retry effects. Compare what an engine schedule can establish with an application-level receipt and monetary effect check.

For Week10, follow one logical ID across the ledger auditor and the run audit. Use T4 and T7 to contrast the common invariants with the request-level test. Demonstrate how both effects of a repeated intent can balance. Use T12 to point out the application seam and limit the database network claim.

[Week03 correctness and fault record](../../docs/week03/Day05/05_正确性与故障注入验收_CN.txt), [test contract in the proposal protocol](../../docs/week02/v1.2/Day04/04_实验协议与实施计划_CN.txt), and the [correctness report](02_Correctness_Testing_and_Fault_Injection_EN.docx).

## Source code references

[LedgerAuditor](../../src/Capstone.Postgres/LedgerAuditor.cs), [correctness gates](../../tests/Capstone.IntegrationTests/CorrectnessGateTests.cs), [key recovery tests](../../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs), [admission control](../../src/Capstone.Api/LabAdmission.cs).

## Learning activities

1. Use T1, T4 and T7 to compare legitimate concurrency, repeated intent and client-visible response loss.
2. Trace T11–T13 through rollback, outcome recovery and lock timeout. Record which assertion inspects the financial write and which inspects the client result.
3. Identify the eligible, triggered and repeated counts in W2/W4. Explain what the W3 and W5 diagnostics isolate.

## Evidence to review

[Engineering smoke archive](https://drive.google.com/file/d/1PRtA34x5CoHxtH-YQjGTZP5c1FKu4U3Y/view), [T1–T13 acceptance table](../../docs/week03/Day05/05_正确性与故障注入验收_CN.txt), and [formal correctness results](../../docs/week04/Day04/04_统计分析与研究发现_CN.txt).

## Self-assessment questions

1. How can the ledger balance with two entries for the same intent?
2. What distinguishes T7 HTTP response loss from T12 commit uncertainty?
3. When does a study window qualify as drained and safe to audit?

## Actual progress to be recorded

Complete after the work takes place.

| Field | Student record |
|---|---|
| Date and time spent | |
| Sources read and walkthrough or verification performed | |
| Evidence link or notes | |
| What I can explain and what I still need to check | |
| Question to take to Week10 | |
