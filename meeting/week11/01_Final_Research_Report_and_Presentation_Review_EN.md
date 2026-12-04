# Final research report and presentation review

Week11, 25–31 January 2027. Prepared discussion draft.

Review the [Assessment 3 English report](../../docs/week04/Day05/Assessment3_Final_Research_Report_EN.docx) with the [Chinese review copy](../../docs/week04/Day05/Assessment3_最终研究报告_CN.docx), [existing final presentation](../../docs/week04/Day06/Assessment3_Final_Presentation_EN.pptx) and [defence notes](../../docs/week04/Day06/Assessment3_答辩与录制提纲_CN.txt). The Week10 presentation is a supervision discussion aid. Use the Assessment 3 deck for the final rehearsal.

| Review area | Evidence and question |
|---|---|
| Literature and contribution (LO1) | Check the three literature themes and their link to the study's specific gap. Verify each reference used to justify the design or an implication. |
| Analysis and engineering (LO3) | Check the frozen design, A–D definitions, RQ1 duplicate intent count, RQ2 P95 cohort and RQ3 paired estimate against the [formal analysis](../../docs/week04/Day04/). Read the result and the corresponding limitation aloud together. |
| Ethics and culture (LO4) | Review the synthetic-only scope and the discussion of weak connectivity, potential unequal harm and Māori data governance in a future deployment. Keep potential implications distinct from measured outcomes. Confirm the course's required ethics documentation. |
| Communication (LO5) | Rehearse the mechanism diagram, experiment matrix and three result charts. Check legibility and verify duration, recording and submission instructions with the current course material. |
| Student authorship | Independently review the argument, add or revise wording as needed, verify sources, and prepare the required AI-use disclosure and private identity fields. |

## Citation and claim verification

Read [P09 Histrio](../LITERATURE_GUIDE.md#p09), PDF pp. 3–4, 9–10 and 13–14, and [P10 DBOS](../LITERATURE_GUIDE.md#p10), pp. 5–7. For each claim the student uses, check author order, year, venue, DOI or official identifier, locator and exact scope against the [original-source evidence matrix](../LITERATURE_GUIDE.md#paper-evidence-matrix). Then verify the separate code or archive that supports the Capstone claim.

| Claim in the academic discussion | Source and scope to verify | Capstone evidence to check |
|---|---|---|
| Actor-based exactly-once processing and a banking experiment | P09 §§3.2, 6.3, 7.1–7.4. Internal inbox and effects are covered, while external HTTP messages can be lost. Full relevant passages are now available. | [T7](../../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) and W4 test an external same-key retry after response loss. |
| Durable workflow steps and compensation | P10 §§7–9. Use the 2026 CIDR programme and official proceedings link. The PDF's 2025 template entry and placeholder are unsuitable as citation metadata. | The [transfer service](../../src/Capstone.Postgres/TransferService.cs) uses an atomic result record and local savepoint. |
| Observable retry effects and independent verification | [P07 Flux](../LITERATURE_GUIDE.md#p07), §§3–4 and 7, and [P15 WriteCheck](../LITERATURE_GUIDE.md#p15), §§2, 5–6. Separate symbolic serverless verification, engine final-state oracle and application trace audit. | [Ledger and receipt evidence](../../docs/week04/Day04/Analysis_Formal.json) gives two distinct correctness outcomes. |
| Contention context and bounded contribution | [P04](../LITERATURE_GUIDE.md#p04) is abstract only. P08 is the published Styx copy. P11 is accessed through ETH with an ACM publication DOI. The targeted review uses 16 recent papers, while Assessment 1 counted 19 screened candidates. | [Workload code](../../experiments/Capstone.Experiments/WorkloadPlan.cs), frozen protocol and results support the case design within one database and offered rate. |
| Implementation references | Assessment 1 cites PostgreSQL 18 for planning. For claims about the measured system, use the matching [PostgreSQL 17 isolation documentation](https://www.postgresql.org/docs/17/transaction-iso.html). The [Idempotency-Key header](https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-idempotency-key-header-09) is cited as an Internet-Draft. | Use the pinned PostgreSQL 17.7 environment and the implemented key scope and response rules from the experimental evidence. |

Record each student-verified claim and its locator before the Week12 review. Carry any genuine citation or scope issue to supervision for disposition in the submission copy.

## Proposed discussion

1. Which claim or limitation needs stronger placement in the report?
2. Is the explanation of the small RQ3 contrast clear in the slides and in the talk?
3. What follow-up is necessary before the Week12 freeze review?

Use the [bilingual discussion script](02_Supervisor_Meeting_Script_EN_CN.docx). Record specific amendments after the meeting in the student's private notes and carry unresolved points to the [Week12 checklist](../week12/01_Final_Review_and_Project_Freeze_EN.md).
