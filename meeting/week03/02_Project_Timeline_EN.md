# Project timeline

Week03 discussion material. The [supervision outline](../../OUTLINE.md) contains the Gantt chart and the deliverable links. Dates use the New Zealand calendar. Supervision entries describe meeting windows.

| Week | Dates (NZ) | Research and implementation focus | Supervision | Estimated student study and preparation hours |
|---|---|---|---|---:|
| Week03 | 30 Nov–6 Dec 2026 | Implementation Outline and Timeline | Regular meeting | 7 |
| Week04 | 7–13 Dec 2026 | System Architecture and Database Design | Regular meeting | 8 |
| Week05 | 14–20 Dec 2026 | Financial Transactions and ACID | Regular meeting | 7 |
| Week06 | 21–27 Dec 2026 | Optimistic Concurrency Control | Holiday / Self-directed Research | 8 |
| Week07 | 28 Dec 2026–3 Jan 2027 | Persistent Idempotency and Recovery | Holiday / Self-directed Research | 9 |
| Week08 | 4–10 Jan 2027 | Correctness Testing and Fault Injection | Holiday / Self-directed Research | 9 |
| Week09 | 11–17 Jan 2027 | Pilot and Formal Experimental Methodology | Holiday / Self-directed Research | 9 |
| Week10 | 18–24 Jan 2027 | Statistical Analysis and Research Findings | Consolidated review of Weeks 06–10 | 12 |
| Week11 | 25–31 Jan 2027 | Final Research Report and Presentation | Regular meeting | 9 |
| Week12 | 1–7 Feb 2027 | Final Review and Research Project Freeze | Preparation for the proposed final meeting | 7 |

**Estimated student effort over ten weeks is 85 hours.** These are planning estimates for study, technical review and meeting preparation. Week10 includes extra time for statistics and the five-topic review. The proposed meeting on 8 February falls outside the estimate.

**Actual historical experiment machine hours** were 3.0522 for the Pilot and 5.3620 for the Formal runs, totalling 8.4142 hours of recorded run time. See the [published analysis](../../docs/week04/Day04/04_统计分析与研究发现_CN.txt).

## Reading within the weekly allowance

Follow the [Week03–Week12 reading plan](../LITERATURE_GUIDE.md#ten-week-reading-and-supervision-plan). It assigns 21 of the existing 85 estimated hours to selected original passages. Use the other 64 hours for code and evidence walkthroughs, preparation, citation review and rehearsal. Keep one claim, exact source location, corresponding project evidence and a limitation in each week's notes. Use those notes in the Week10 consolidated discussion, then verify the citations in Week11 and the final evidence links in Week12.

## Dependencies and handover

| When | Study activity and check |
|---|---|
| Week03 | Connect the research questions to the current implementation and evidence. Rehearse the project scope and review sequence. |
| Week04 | Trace the client, API, transaction, schema and independent audit. Draw the storage boundaries. |
| Week05 | Work through relative updates, row locking, rollback and the shared account and ledger invariants. |
| Week06 | Trace version reads, conditional updates, full transaction retries and the evidence under contention. |
| Week07 | Follow key ownership, fingerprint mismatch, replay, savepoints and recovery from an ambiguous outcome. |
| Week08 | Match T1–T13 to their oracles and distinguish W2, W4 and T12 fault boundaries. |
| Week09 | Trace the pilot sizing rule, the frozen block design, the evidence and the invalid run policy. |
| Week10 | Explain RQ1–RQ3 using the frozen results, the effect sizes and the limits of mechanism evidence. |
| Week11 | Read and rehearse the existing Assessment 3 report and presentation. Note changes raised at actual reviews. |
| Week12 | Check readiness against student review, recorded supervisor feedback and the academic requirements. |

The student continues implementation walkthroughs, verification, reading and academic preparation through the 21 December 2026–17 January 2027 holiday period. Week06–Week09 have no supervisor meeting. The Week10 consolidated review covers Weeks 06–10 and is the first planned meeting after the break.

The Week11 review uses the existing [Assessment 3 reports](../../docs/week04/Day05/) and [presentation](../../docs/week04/Day06/). Week12 applies the [freeze checklist](../week12/01_Final_Review_and_Project_Freeze_EN.md) and prepares the package for closure.

## Final milestones

- **7 February 2027 — Target Research Project Completion & Freeze.** Check student review, supervisor feedback received to date and academic readiness.
- **8 February 2027 — Proposed Final One-to-One Supervisor Meeting & Project Closure.** On the first day of Week13 (NZ), use the [Week12 bilingual script](../week12/02_Supervisor_Meeting_Script_EN_CN.docx) for the proposed review. The meeting and closure are subject to supervisor availability, feedback and institutional assessment requirements.

Regular research and development ends with Week12. The 8 February date is reserved for the proposed review meeting.
