# Implementation outline

Week03, 30 November–6 December 2026. Prepared discussion draft.

**Purpose**  Explain how the existing implementation and evidence answer the three research questions, then agree on the sequence for reading and academic review. Start with the [supervision outline](../../OUTLINE.md) and the [project timeline](02_Project_Timeline_EN.md).

## Research scope

The study uses a local synthetic NZD transfer service. All four configurations share PostgreSQL READ COMMITTED, safety predicates, relative balance updates and one transaction per write attempt. Two independent switches supply A (both off), B (OCC), C (persistent key) and D (both). The research asks which correctness outcomes occur (RQ1), what performance costs appear under the defined workload (RQ2), and how the OCC × key throughput interaction differs between concurrent same-key delivery and response loss (RQ3). See the [research questions and their measures](../../docs/week02/v1.2/Day03/03_研究空白与研究问题_CN.txt).

## What prior work leaves for this study

Read [P13 Tang et al.](../LITERATURE_GUIDE.md#p13), PDF pp. 2–3 and 9–10, for the eight-application study and examples of separating validation from the protected write. Read [P16 RTSFaaS](../LITERATURE_GUIDE.md#p16), pp. 5 and 10–12, to see how distributed leases and skew affect the scope of an experiment. The first study motivates an atomic version predicate. The second gives a contrast in deployment and cost mechanisms. The documented gap is a matched study of application version validation and persistent HTTP intent on one safe baseline.

Point to the guarded balance write in the [transfer service](../../src/Capstone.Postgres/TransferService.cs). Then show the [frozen workload and result](../../docs/week04/Day04/) to explain the difference between the shared financial outcome, performance at 120 requests/s, and the W2/W4 interaction. Use [the guide's evidence chains](../LITERATURE_GUIDE.md#from-literature-to-measured-results) to prepare a claim and limitation for each RQ.

## Implementation and evidence to walk through

| Area | What to explain | Where to look |
|---|---|---|
| API and input | A logical intent may reach the API through distinct HTTP attempts. Admission separates run phases and preserves request identity in traces. | [API](../../src/Capstone.Api/LabApi.cs), [domain types](../../src/Capstone.Core/Transfer.cs) |
| Shared transfer | Relative balance updates use active and sufficient-funds predicates. Stable row order, rollback and ledger writes support the financial invariants. | [TransferService](../../src/Capstone.Postgres/TransferService.cs), [migration](../../src/Capstone.Postgres/Migrations/001_initial.sql) |
| Two policy switches | Version validation can retry a stale attempt. A durable key claims one intent and replays its saved result. | [Policy](../../src/Capstone.Core/TransferPolicy.cs), [durable key store](../../src/Capstone.Postgres/DurableKeys.cs) |
| Verification | Join intent, attempt, committed effects and receipts. Verify transfer and account-level invariants independently. | [Ledger audit](../../src/Capstone.Postgres/LedgerAuditor.cs), [test and fault record](../../docs/week03/Day05/05_正确性与故障注入验收_CN.txt) |
| Experimental evaluation | Use five valid Pilot blocks for sizing and ten Formal blocks for matched comparisons. | [Pilot evaluation](../../docs/week03/Day06/06_Pilot实验与精度评估_CN.txt), [frozen Formal protocol](../../docs/week04/Day01/01_正式实验协议_CN.txt) |
| Analysis | Estimate factor effects per block. Use the paired scenario contrast and keep exploratory request traces separate from the registered estimate. | [Formal analysis and figures](../../docs/week04/Day04/) |

## Review sequence and checks

1. In Weeks 04–05, trace one valid transfer and one rejection through the architecture, schema, SQL and audit. Be able to explain why the baseline is a valid comparison group.
2. In Weeks 06–09, study OCC, persistent keys, fault verification and experimental methodology independently. Build a brief trace or annotated comparison for each theme. Record personal progress in the four weekly plans as the work happens.
3. In Week10, use the consolidated review to connect these topics to RQ1–RQ3. Bring the original charts and the exact inference and measurement boundaries.
4. In Week11, check the existing Assessment 3 report and rehearse its presentation. In Week12, resolve outstanding review items and check readiness for the 7 February 2027 freeze target.

## Questions for the Week03 meeting

- Are the links from RQ1–RQ3 to implementation, measurements and evidence clear?
- Which design trade-offs should the Week04–05 walkthroughs emphasise?
- Does the planned Week10 discussion cover the material that should carry into the final report and defence?

Record decisions and any change to the plan after the meeting.
