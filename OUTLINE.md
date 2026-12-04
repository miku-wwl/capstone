# MSE907 Capstone supervision outline

[Research proposal](docs/week02/v1.2/) · [Learning guide](docs/LEARNING_GUIDE.md) · [Study and reproduction](README.md) · [Literature guide](meeting/LITERATURE_GUIDE.md) · [Week03 timeline](meeting/week03/02_Project_Timeline_EN.md)

**Study title**  Evaluating Data Consistency and Performance Trade-offs in Financial Transaction Systems under Concurrent and Retry-Prone Workloads

## Scope and status

The prototype and its archived Pilot and Formal experiments supply the technical evidence. This schedule covers the student's reading, implementation walkthroughs, evidence checks and preparation for supervision from 30 November 2026 to 7 February 2027 (New Zealand dates). The Week03–Week12 labels refer to this schedule. The dated engineering records under [docs/week03](docs/week03/) and [docs/week04](docs/week04/) are the original research history.

### Research and implementation activities

Follow one shared PostgreSQL transaction from the API through the account and ledger writes. Then compare OCC and persistent request keys, verify outcomes independently, and use the matched experiments to explain the correctness and performance findings. Learn from the existing prototype and frozen evidence. Use isolated verification when a check is useful.

### Independent study and supervision

Independent reading, source walkthroughs, technical verification, literature review and academic preparation continue through all ten weeks. Week06–Week09 are **Holiday / Self-directed Research** weeks with no supervisor meetings. Week10 is the first planned meeting after the break and reviews Weeks 06–10 together. Week12 covers the student's final review and preparation for the proposed closure meeting on 8 February. Record actual feedback after each meeting.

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

**Estimated student effort over ten weeks is 85 hours.** These are planning estimates for study, technical review and meeting preparation. Week10 allows extra time to verify the statistics and rehearse the five-topic review. The proposed meeting on 8 February falls outside the estimate.

**Actual historical experiment machine hours** were 3.0522 for the Pilot and 5.3620 for the Formal runs, totalling 8.4142 hours. This run time is separate from student effort. See the [published analysis](docs/week04/Day04/04_统计分析与研究发现_CN.txt).

## Reading and evidence for supervision

The [ten-week reading plan](meeting/LITERATURE_GUIDE.md#ten-week-reading-and-supervision-plan) assigns one or two focus papers per week within the 85-hour estimate. Begin with the cited pages, then find the matching source code, test and archived outcome. Bring one finding and its limit to each discussion. During Weeks 06–09, keep those notes for the Week10 consolidated review.

The [paper evidence matrix](meeting/LITERATURE_GUIDE.md#paper-evidence-matrix) identifies the actual Drive copies and formal citations. Fifteen papers have verified passages from archived PDFs. P04 supplies abstract-level background. The two foundational papers are public source readings. The [Week11 citation review](meeting/week11/01_Final_Research_Report_and_Presentation_Review_EN.md) and [Week12 checklist](meeting/week12/01_Final_Review_and_Project_Freeze_EN.md) carry the evidence into academic review and the proposed closure.

## Gantt chart

Bars refer to research or review windows. The Week10 marker denotes the week containing the consolidated meeting. The 7 February freeze target and the proposed 8 February supervisor meeting appear as separate date markers.

~~~mermaid
gantt
    title MSE907 Capstone research and supervision
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    todayMarker off
    section Research and implementation
    Week03 Implementation outline       :r03, 2026-11-30, 7d
    Week04 Architecture and data design :r04, 2026-12-07, 7d
    Week05 Financial transactions        :r05, 2026-12-14, 7d
    Week06 OCC                           :r06, 2026-12-21, 7d
    Week07 Idempotency and recovery       :r07, 2026-12-28, 7d
    Week08 Correctness and faults        :r08, 2027-01-04, 7d
    Week09 Experimental methodology     :r09, 2027-01-11, 7d
    Week10 Statistics and findings       :r10, 2027-01-18, 7d
    Week11 Report and presentation       :r11, 2027-01-25, 7d
    Week12 Final review                  :r12, 2027-02-01, 7d
    section Independent study
    Week03–05 Reading and walkthroughs   :i03, 2026-11-30, 21d
    Week06–09 Holiday / Self-directed Research :i06, 2026-12-21, 28d
    Week10–12 Analysis and academic preparation :i10, 2027-01-18, 21d
    section Supervision windows
    Week03 Regular meeting               :s03, 2026-11-30, 7d
    Week04 Regular meeting               :s04, 2026-12-07, 7d
    Week05 Regular meeting               :s05, 2026-12-14, 7d
    Consolidated Supervision Milestone (Week10) :milestone, s10, 2027-01-18, 0d
    Week11 Regular meeting               :s11, 2027-01-25, 7d
    Proposed final one-to-one meeting and closure :milestone, s13, 2027-02-08, 0d
    section Academic milestones
    Week11 Review report and presentation :a11, 2027-01-25, 7d
    Target research completion and freeze :milestone, a12, 2027-02-07, 0d
~~~

## Academic deliverables

| Week | Materials |
|---|---|
| [Week03](meeting/week03/) | Implementation outline, project timeline, bilingual discussion draft |
| [Week04](meeting/week04/) | Architecture and database design report, bilingual discussion draft |
| [Week05](meeting/week05/) | Financial transactions and ACID report, bilingual discussion draft |
| [Week06](meeting/week06/) | Weekly research plan and OCC technical report |
| [Week07](meeting/week07/) | Weekly research plan and durable key technical report |
| [Week08](meeting/week08/) | Weekly research plan and correctness technical report |
| [Week09](meeting/week09/) | Weekly research plan and methodology technical report |
| [Week10](meeting/week10/) | Consolidated progress review, statistics report, 12-slide presentation, bilingual script |
| [Week11](meeting/week11/) | Final report and presentation review, bilingual discussion draft |
| [Week12](meeting/week12/) | Freeze criteria and review checklist, bilingual discussion draft |

The [Week10 review](meeting/week10/) connects the themes from concurrency control to request identity, correctness verification, experimental evaluation and statistical findings. The [Assessment 3 report](docs/week04/Day05/) and [final presentation](docs/week04/Day06/) are the versions to review in Week11.

## Research freeze and proposed closure

- **7 February 2027 — Target Research Project Completion & Freeze.** Complete the student review, address supervisor feedback received to date, and check that the report, slides and evidence meet the applicable requirements. Use the [Week12 checklist](meeting/week12/01_Final_Review_and_Project_Freeze_EN.md) to record readiness.
- **8 February 2027 — Proposed Final One-to-One Supervisor Meeting & Project Closure.** This falls on the first day of Week13 (NZ). Use the [Week12 bilingual script](meeting/week12/02_Supervisor_Meeting_Script_EN_CN.docx) to review the package and discuss closure. The meeting and closure are subject to supervisor availability, feedback and institutional assessment requirements.

The ten-week research and development schedule ends on 7 February. The 8 February date is reserved for the proposed review meeting.
