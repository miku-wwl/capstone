# Capstone literature guide

[Supervision outline](../OUTLINE.md) · [Drive literature archive](https://drive.google.com/drive/folders/1vGmhli8Rfdl-fuzYw4slsgI4uCZa4aXa) · [proposal questions](../docs/week02/v1.2/Day03/03_研究空白与研究问题_CN.txt) · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

Use this guide to follow a research claim from its original paper to the relevant transfer code, experiment and measured result. Read the core pages before the week's code walkthrough. Record the passage, what the authors measured, its scope and one implication you can explain in your own words. The labels below describe the review for these materials. The student's own reading and supervision discussion are pending.

## Access and evidence

| Item | Status in this revision |
|---|---|
| Recent working set | 16 papers, P01–P16. The original Assessment 1 list of 19 screened candidates is a separate search record. |
| Drive readback | 15 archived PDFs opened from the connected archive. All 15 supplied relevant passages checked against their title, authors, venue and identifiers. |
| Abstract-only | P04. Official metadata and abstract checked. Full text unavailable. |
| Previous records only | 0 papers used solely from earlier notes. Prior evidence states and search counts describe when earlier checks took place. |
| Foundations | F01 RIFL and F02 Beldi. Both public original PDFs checked. These are outside the 16-paper set and the Drive archive. |

Page numbers below are **one-based PDF pages**, including any cover. Use the section, table or figure number when viewing another copy. DOI links point to the formal publication. Where the venue provides a proceedings identifier without a DOI, use the official proceedings link. Downloaded PDFs belong outside the repository. Drive links require the student's existing access.

The Drive `Literature_Index.md` reflects earlier download statuses. The actual folder contents supersede those statuses for this review. Assessment 1 described the Histrio excerpts that were available at the time. The complete P09 PDF now supports the relevant text, banking evaluation and external-network limitation. Cite P08 from the published article and P11 from the ACM article DOI, with the ETH copy as the access version. P10's CIDR programme dates the paper to 2026 and the PDF contains a 2025 template year and a placeholder DOI. Use the official proceedings URL. [CIDR programme](https://www.cidrdb.org/cidr2026/program.html)

## Ten-week reading and supervision plan

The readings and source checks below fit the existing **85-hour** plan. Reading time is taken from the existing weekly allowance. Week06–09 check results during self-directed study and take the notes to the Week10 consolidated review. The historical Pilot and Formal run time is 8.4142 machine hours. The February closure meeting remains proposed and subject to supervisor availability, feedback and institutional assessment requirements.

| Week and effort | Core pages and reason to read | What to trace and explain |
|---|---|---|
| [Week03](week03/) · 7 h (2 h reading, 3 h implementation and evidence, 2 h discussion prep) | [P13](#p13) pp. 2–3, 9–10 and [P16](#p16) pp. 5, 10–12. Compare application coordination with an RDMA workflow. | Find the guarded relative update in the [transfer service](../src/Capstone.Postgres/TransferService.cs) and connect the two toggles to the [proposal questions](../docs/week02/v1.2/Day03/03_研究空白与研究问题_CN.txt). Open the Formal RQ2 table to show what is measured at 120 requests/s. Explain why an eight-app case study plus a serverless benchmark leaves a bounded comparison gap. |
| [Week04](week04/) · 8 h (2 h reading, 4 h architecture trace, 2 h preparation) | [P06](#p06) pp. 5–8, 10–11 and [P12](#p12) pp. 6–7, 11–14. Identify atomic boundaries, compensation and delivery guarantees. | Annotate API, [schema](../src/Capstone.Postgres/Migrations/001_initial.sql), transaction and HTTP reply. Use T7 from the [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) and W4 from the [formal protocol](../docs/week04/Day01/) to show how a financially complete transfer can have a missing response. Explain the boundary before mentioning any throughput. |
| [Week05](week05/) · 7 h (2 h reading, 3 h SQL walkthrough, 2 h meeting prep) | [P13](#p13) pp. 8–10, selective revisit and [P08](#p08) pp. 8–12, 17–19. Compare atomic validate/write with distributed deterministic commit and replay. P11 is optional context. | Walk a two-account update in the [transfer service](../src/Capstone.Postgres/TransferService.cs). Show the rollback and bounded retry in [T8–T9](../tests/Capstone.IntegrationTests/VersionValidationTests.cs). Use the common-invariant result across 160 runs to explain why a shared safe baseline is essential, then use one duplicate intent to distinguish request semantics. |
| [Week06](week06/) · 8 h (2 h reading, 4 h code and results, 2 h notes) | [P01](#p01) pp. 9–15 and [P03](#p03) pp. 5–10, 14–16. See how engine comparisons control confounders and prioritise selected transactions. P02 and P05 support interpretation. | Pair the expected version predicate with [T8–T9](../tests/Capstone.IntegrationTests/VersionValidationTests.cs) and compare 372 low-contention and 5,681 high-contention conflicts with their attempt denominators in the [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt). Write a one-minute explanation of what the project controls and why it implements no priority scheme. |
| [Week07](week07/) · 9 h (3 h reading, 4 h recovery trace, 2 h notes) | [P07](#p07) pp. 5–7, 11–13 and [P09](#p09) pp. 3–4, 6–10, 13–14, 18. Identify what is made durable and which failures the guarantee covers. F01/F02 and P08/P10/P14 are support. | Trace claim, fingerprint, commit, response loss and replay in the [durable keys](../src/Capstone.Postgres/DurableKeys.cs) and the [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs). Compare W2/W4 duplicate counts. Prepare to explain why a committed actor inbox item and a client key across HTTP attempts have different scopes. |
| [Week08](week08/) · 9 h (2 h reading, 5 h test and fault walkthrough, 2 h notes) | [P15](#p15) pp. 2–3, 6–9 and [P07](#p07) pp. 6–7, 12, selective revisit. Compare an independent oracle with retry-observability checks. | Trace one logical ID through the [run audit and metrics](../experiments/Capstone.Experiments/RunEvidence.cs) and [ledger auditor](../src/Capstone.Postgres/LedgerAuditor.cs). Use T4 and T7 to contrast two valid ledger effects with one matching receipt and T12 to locate the simulated uncertainty boundary. Explain zero common-invariant violating cells and 56,532 duplicate intents as separate outcomes. |
| [Week09](week09/) · 9 h (2 h reading, 5 h protocol and Pilot trace, 2 h notes) | [P05](#p05) pp. 7–9, 12–14, 24–26 and [P16](#p16) pp. 10–13, selective revisit. Separate workload controls from measured conflicts and system capacity. P04 is abstract-level support. | Use the [workload plan](../experiments/Capstone.Experiments/WorkloadPlan.cs), [Pilot review and sizing](../docs/week03/Day06/) and [formal protocol](../docs/week04/Day01/) to connect fixed hot-set and repeat assignment to matched blocks. Trace 91 archived Pilot cells to the 80 valid cells that informed sizing. Explain to Week10 why the 160 Formal runs are ten block replicates and why the offered load sets the scope of RQ2. |
| [Week10](week10/) · 12 h (2 h reading, 5 h comparison and statistics, 5 h rehearsal) | [P02](#p02) pp. 4, 9 and [P14](#p14) pp. 4–8, 12–14. Contrast retry and durability cost. Revisit the Week06–09 notes alongside the [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt). | Show the latency and duplicate figures from the [archived results](../docs/week04/Day04/Analysis_Formal.json). Compute one paired contrast using the [analysis scripts](../experiments/analysis/) and one matching case from the [matched-trace analysis](../docs/week04/Day04/RQ3_Mechanism_Analysis.json). Explain a positive but small RQ3 contrast and a qualitative contribution. Reserve detailed paper mechanisms for questions after the 10–15 minute core. |
| [Week11](week11/) · 9 h (2 h source reading, 5 h citation and claim checks, 2 h rehearsal) | [P09](#p09) pp. 3–4, 9–10, 13–14, targeted reread and [P10](#p10) pp. 5–7. Check the limits of internal processing and workflow claims before using them in the final presentation. | Use the [Week11 citation review](week11/01_Final_Research_Report_and_Presentation_Review_EN.md) to pair final report statements with passages and the archive. Check P07 and P15 as supporting sources. Bring one exact claim, its source and its separate Capstone evidence for discussion. |
| [Week12](week12/) · 7 h (2 h targeted reading, 3 h evidence checks, 2 h meeting prep) | [F01](#f01) pp. 3–6 and [F02](#f02) pp. 7–12, 13–15. Check identity, atomic completion and retention in the earlier work. | Use the [Week12 readiness checks](week12/01_Final_Review_and_Project_Freeze_EN.md). Follow one prior claim to a source locator, one archived outcome back to code, and one limitation to the experiment boundary. Explain remaining student and supervisor steps at the proposed conditional 8 February closure meeting. |

## From literature to measured results

| Research topic | Published result and limit | Gap and design choice | Code, test, measured outcome and interpretation |
|---|---|---|---|
| Concurrency on a shared baseline | [P01](#p01) §§5–6 isolates implementation factors. [P03](#p03) §§3 and 5 shows engine priorities serve a different goal. Neither measures an HTTP API toggle. | RQ2 compares one guarded expected-version predicate and bounded retry on a shared safe baseline. | The [transfer service](../src/Capstone.Postgres/TransferService.cs) and [T8–T9](../tests/Capstone.IntegrationTests/VersionValidationTests.cs) show the code path and conflict handling. W1-high recorded a +4.149 ms OCC main effect on conditional P95 (95% CI +3.160 to +5.138), with 5,681 conflicts in 149,668 B/D attempts. This measures the combined policy at the tested load. |
| Duplicate delivery and durable completion | [P07](#p07) §§3–4, 7 distinguishes replay transparency from no crash. [P09](#p09) §§3.2, 6.3 locates its actor guarantee inside the system. [F01](#f01) §4.1 pairs identity with durable effects. | RQ1 asks whether the same external logical intent can produce multiple financial effects. Claim the scoped key and commit the completion with the effect. | The [durable keys](../src/Capstone.Postgres/DurableKeys.cs), [transfer service](../src/Capstone.Postgres/TransferService.cs) and [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) (T4/T7/T11) establish the choices. W2/W4 produced 56,532 duplicated intents in A/B and zero observed in C/D. The comparison is bounded by these delivery modes and the tested key scope. |
| Independent correctness checking | [P15](#p15) §§2, 5 and 6 tests write-specific serializability with a separate final-state oracle. Its engine-level property differs from this API's intent and receipt contract. | RQ1 needs both per-account reconciliation and attribution of effects to a logical request. | The [ledger auditor](../src/Capstone.Postgres/LedgerAuditor.cs), [run audit and metrics](../experiments/Capstone.Experiments/RunEvidence.cs) and T1–T13 check related but distinct properties. All 160 formal cells showed zero common-invariant violations. Keys-off duplicate effects could still reconcile, which is why the intent-to-effect join matters. |
| Controlled contention and measurement | [P05](#p05) pp. 7–9, 12–14 measures conflict and retry amplification when adapting execution. [P16](#p16) §4.3 identifies distribution-sensitive limits of leasing. | RQ2 uses fixed policies, recorded diagnostics and matched W1 groups. RQ3 uses paired W2/W4 interactions instead of cross-runtime performance multiples. | The [workload plan](../experiments/Capstone.Experiments/WorkloadPlan.cs), [Pilot review and sizing](../docs/week03/Day06/) and [formal protocol](../docs/week04/Day01/) fix the offered rate, hotspot, repeat assignment and block unit. All W1 means were 119.987–119.995 confirmations/s at 120 offered. Capacity requires another study. |
| Scenario interaction and explanation | [P07](#p07) §3 and [P09](#p09) §3.2 separate effects and observable outcomes under different delivery and system boundaries. Their designs do not estimate the W2/W4 contrast. | RQ3 uses a preregistered paired contrast to ask how OCC × key changes when the delivery scenario changes. | The [archived results](../docs/week04/Day04/Analysis_Formal.json) gives +0.041667 confirmations/s [0.020450, 0.062883], or about +2.5 per 60 seconds on the interaction scale. The [matched-trace analysis](../docs/week04/Day04/RQ3_Mechanism_Analysis.json) associates 27 W2 A-two/B-one cases with retry exhaustion, with one reverse dispatch case. The exploratory traces cannot identify a causal pathway. Both estimates and limits come from the Capstone data. |

The contribution is a matched comparison of two application policies on the same safe transfer baseline, with independent audit and recorded design boundaries. The cited work provides mechanisms and comparison points. Differences in systems, workloads, denominators and outcome definitions rule out numerical rankings across papers.

## Paper evidence matrix

### P01

Huang, Y., Qian, W., Kohler, E., Liskov, B., & Shrira, L. (2022). Opportunities for optimism in contended main-memory multicore transactions. *The VLDB Journal, 31*(6), 1239–1261. [DOI 10.1007/s00778-021-00719-9](https://doi.org/10.1007/s00778-021-00719-9)

- **Copy and access** — Harvard DASH author version with a repository cover and the journal DOI. PDF archived · `P01_Huang_2022_Opportunities_for_Optimism.pdf` · 24 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/16lu3hel0-EON0BE8sJnP0cDU9uz0ZZm8/view).
- **Read** — §4 (p. 9), §§5–6 (pp. 10–15), §§7–8 (pp. 15–22).
- **Question and method** — Isolate concurrency-control costs from differences in implementations. The authors compare OCC, MVCC and TicToc in STOv2 under TPC-C and other workloads, then vary implementation factors such as backoff, allocation and indexes.
- **Finding and limits** — With matched implementation choices, the OCC variant did not collapse in their high-contention TPC-C. Deferred updates and timestamp splitting helped where the workload could use them. The result concerns in-memory engines and workload-specific optimisations.
- **Capstone connection** — Week06 core, Week09 support. RQ2. Hold SQL, ledger, environment and workload constant when toggling the version predicate. Compare W1-low/high conflicts and bounded retries in `TransferService.cs` and T8–T9. Do not treat STOv2 throughput as a benchmark for these HTTP transfers. [transfer service](../src/Capstone.Postgres/TransferService.cs) · Harvard DASH author version with a repository cover and the journal DOI · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P02

Chen, Y., Yu, X., Koutris, P., Arpaci-Dusseau, A. C., Arpaci-Dusseau, R. H., & Shu, J. (2022). Plor: General transactions with predictable, low tail latency. In *Proceedings of the 2022 International Conference on Management of Data* (pp. 19–33). ACM. [DOI 10.1145/3514221.3517879](https://doi.org/10.1145/3514221.3517879)

- **Copy and access** — ACM proceedings copy with SIGMOD and copyright front matter. PDF archived · `P02_Chen_2022_Plor.pdf` · 15 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/11XWvn_vln854-_Xh3twt8hBncjn0Sz_L/view).
- **Read** — §§2–4 (pp. 2–7), §6.2 and Fig. 6 (p. 9), conclusion (p. 13).
- **Question and method** — Repeated aborts and locking can hurt different parts of the latency distribution. Plor combines optimistic reads with pessimistic write locking and timestamp-based priority.
- **Finding and limits** — The YCSB-A comparison shows a throughput and tail-latency trade-off. The explicit limitations include single-node transactions and possible higher median latency. Its p99.9 engine latency differs from the Capstone's client conditional P95.
- **Capstone connection** — Week06 support, Week10 core. RQ2. Interpret `RunEvidence.cs` retry counts and W1 latency jointly. The frozen API has bounded full retries and a fixed arrival rate, with neither Plor's lock design nor its priority scheduler. [transfer service](../src/Capstone.Postgres/TransferService.cs) · ACM proceedings copy with SIGMOD and copyright front matter · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P03

Ye, C., Hwang, W.-C., Chen, K., & Yu, X. (2023). Polaris: Enabling transaction priority in optimistic concurrency control. *Proceedings of the ACM on Management of Data, 1*(1), Article 44. [DOI 10.1145/3588724](https://doi.org/10.1145/3588724)

- **Copy and access** — ACM published article. PDF archived · `P03_Ye_2023_Polaris.pdf` · 24 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/11pU5W9BVr6eJr3Ocrn_KQYA_g2y-angU/view).
- **Read** — §§3.2–3.6 (pp. 5–10), §§5.1–5.4 (pp. 13–19), especially Figs. 2–4.
- **Question and method** — When conflicts are frequent, selected transactions should have a better chance to finish. Entry-level OCC in DBx1000 is extended with priority-aware reservations and an abort-aware assignment policy.
- **Finding and limits** — The evaluation found tail benefits for prioritised transactions in the tested skewed workloads. Assigning high priority too widely could reduce throughput. The priority protocol, in-memory engine and p99.9 metric differ from the transfer service.
- **Capstone connection** — Week06 core, Week10 support. RQ2. In `TransferService.cs` and T8–T9, identify what rolls back and why. Compare W1 latency and retries. Treat priority as a distinct future design with its own fairness trade-offs. [transfer service](../src/Capstone.Postgres/TransferService.cs) · ACM published article · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P04

Zhang, C., Li, Y., Zhang, R., Qian, W., & Zhou, A. (2023). Scalable and quantitative contention generation for performance evaluation on OLTP databases. *Frontiers of Computer Science, 17*(2), Article 172202. [DOI 10.1007/s11704-022-1056-2](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-022-1056-2)

- **Copy and access** — Publisher abstract and issue metadata. Issue year 2023. Abstract only — full text unavailable · No local or Drive PDF.
- **Read** — Publisher abstract.
- **Question and method** — The abstract motivates scalable, quantitative generation of contention in OLTP evaluation. It describes a controllable approach at the level of its stated objective.
- **Finding and limits** — Abstract only. Algorithm, parameters, experimental numbers and detailed limitations require the full text. Evidence supports the motivation for measuring contention.
- **Capstone connection** — Week09 support. RQ2/RQ3. Use this source for context. The implemented hot-set, admission and repeat assignments come from the frozen protocol and `WorkloadPlan.cs`. [workload plan](../experiments/Capstone.Experiments/WorkloadPlan.cs) · [run audit and metrics](../experiments/Capstone.Experiments/RunEvidence.cs) · [formal protocol](../docs/week04/Day01/) · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P05

Kanimozhi, R., Mary, M. A. S., & Johnson, S. (2026). Stabilizing distributed OLTP under high contention via measurement-driven adaptive concurrency control. *Scientific Reports, 16*, Article 31471. [DOI 10.1038/s41598-026-60165-x](https://doi.org/10.1038/s41598-026-60165-x)

- **Copy and access** — Scientific Reports published article. PDF archived · `P05_Kanimozhi_2026_MD_ACC.pdf` · 29 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/1m9ehXCIk0GPesCZ593DbtQp9lEtD30di/view).
- **Read** — Runtime measurement (pp. 7–9), testbed (pp. 12–14), high contention evaluation and limits (pp. 22–26).
- **Question and method** — Abort cascades and long waits can destabilise static policies. MD-ACC combines conflict, abort, queue and retry measurements, then changes waiting, retry and admission behaviour with hysteresis.
- **Finding and limits** — The authors report lower aborts and steadier throughput against tested baselines in a synthetic distributed OLTP testbed. Persistent trend detection can delay response to spikes. External validity for industrial and multi-tenant deployments is open.
- **Capstone connection** — Week06 support, Week09 core. RQ2. Compare W1 attempt denominators and `RunEvidence.cs` diagnostics to distinguish intended hot-set from realised contention. The Capstone uses fixed policies and measures their costs. [workload plan](../experiments/Capstone.Experiments/WorkloadPlan.cs) · [run audit and metrics](../experiments/Capstone.Experiments/RunEvidence.cs) · [formal protocol](../docs/week04/Day01/) · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P06

de Heus, M., Psarakis, K., Fragkoulis, M., & Katsifodimos, A. (2022). Transactions across serverless functions leveraging stateful dataflows. *Information Systems, 108*, Article 102015. [DOI 10.1016/j.is.2022.102015](https://doi.org/10.1016/j.is.2022.102015)

- **Copy and access** — TU Delft cover identifies final published version. PDF archived · `P06_de_Heus_2022_Serverless_Transactions.pdf` · 17 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/1hKsBCHr5LVetraJJq81hpc2m8brBjcVx/view).
- **Read** — §§3.3–5 (pp. 5–8), §§7–8 (pp. 9–14), especially Fig. 7.
- **Question and method** — Coordinate transfers across Stateful Functions. The implementation adds coordinators for sagas with application compensation and for two-phase commit with stronger isolation.
- **Finding and limits** — On their YCSB-derived workload, locking made two-phase commit more costly at smaller key sets. The gap narrowed with more keys. StateFun, Kafka, its checkpoint domain and the uniform-key experiment set the scope.
- **Capstone connection** — Week04 core, Week05 support. RQ1/RQ2. Follow `TransferService.cs` and the migration from transfer to ledger and completion in one database transaction. Contrast the transaction boundary and retries with distributed compensation. [schema](../src/Capstone.Postgres/Migrations/001_initial.sql) · [transfer service](../src/Capstone.Postgres/TransferService.cs) · [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) · [formal protocol](../docs/week04/Day01/)

### P07

Ding, H., Wang, Z., Shen, Z., Chen, R., & Chen, H. (2023). Automated verification of idempotence for stateful serverless applications. In *17th USENIX Symposium on Operating Systems Design and Implementation* (pp. 887–910). USENIX Association. [Official proceedings entry](https://www.usenix.org/conference/osdi23/presentation/ding)

- **Copy and access** — USENIX proceedings PDF with cover. BibTeX 288554. PDF archived · `P07_Ding_2023_Flux.pdf` · 25 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/1BadNPp5dX9aTpdPByVViZkmfChhJvJq5/view).
- **Read** — §§3–4 (pp. 5–7), §§5–6 (pp. 7–11), §§7–8 (pp. 11–15), Table 2.
- **Question and method** — Retries may change observable shared state. Flux defines idempotence consistency, reasons about interleavings using symbolic verification and recommends which operations need durable protection.
- **Finding and limits** — The evaluation reports previously unknown issues in 12 of 27 applications. Supported program features and the verifier's coverage constrain the result. Loops can make verification inconclusive. The Capstone audit is an empirical oracle for a specified transfer contract.
- **Capstone connection** — Week07 and Week08 core, Week10 support. RQ1. Compare repeated HTTP intents with Flux's retry semantics. `DurableKeys.cs`, T4/T7 and W2/W4 connect the two guarantees. The project observed duplicate effects with keys off and none with keys on in the tested runs. [durable keys](../src/Capstone.Postgres/DurableKeys.cs) · [transfer service](../src/Capstone.Postgres/TransferService.cs) · [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P08

Psarakis, K., Christodoulou, G. C., Siachamis, G., Fragkoulis, M., & Katsifodimos, A. (2025). Styx: Transactional stateful functions on streaming dataflows. *Proceedings of the ACM on Management of Data, 3*(3), Article 226. [DOI 10.1145/3725363](https://doi.org/10.1145/3725363)

- **Copy and access** — TU Delft repository final published version, with ACM article and cover. PDF archived · `P08_Psarakis_2025_Styx.pdf` · 29 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/1qEPz3CcE_Sbj7ifbiYzKF2RZE2vQnuAa/view).
- **Read** — Transaction pipeline (pp. 8–12), recovery and external calls (pp. 15–18), benchmarks (pp. 19–23), conclusion (p. 25).
- **Question and method** — Provide distributed transactions across arbitrary function call graphs. Styx discovers call boundaries, executes deterministic epochs and replays a persistent input stream on recovery.
- **Finding and limits** — The published scaling and throughput results are for Styx's benchmark and architecture. Determinism is central and external services must support idempotency for the described external call protocol.
- **Capstone connection** — Week05 core, Week07 support. RQ1/RQ2. Contrast deterministic workflow recovery with a single PostgreSQL rollback and request-key replay in `TransferService.cs`. Use T7/T11 to identify the local boundary. [schema](../src/Capstone.Postgres/Migrations/001_initial.sql) · [transfer service](../src/Capstone.Postgres/TransferService.cs) · [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) · [formal protocol](../docs/week04/Day01/)

### P09

De Martini, L., Buttiglieri, G. N., & Margara, A. (2026). Histrio: Actor-based programming and correctness guarantees for serverless environments. *Information Systems, 140*, Article 102724. [DOI 10.1016/j.is.2026.102724](https://doi.org/10.1016/j.is.2026.102724)

- **Copy and access** — Elsevier journal article with the complete 21-page PDF. PDF archived · `P09_De_Martini_2026_Histrio.pdf` · 21 pages · Full-text evidence verified in this revision (sections listed below) · [Drive PDF](https://drive.google.com/file/d/1l7QHAGpyprTKVAif38gwJBBEOrn555_Q/view).
- **Read** — §§3.1–3.2 (pp. 3–4), §§5.1–5.4 (pp. 6–8), §6.3 Lemmas 1–3/Theorem 4 (pp. 9–10), §§7.1–7.4 (pp. 10–18), banking Tables 1–3 and Figs. 5–6.
- **Question and method** — Histrio serialises each actor's handling of inbox entries. Entries have a shard/timestamp address and sender/receiver fields. Processing atomically updates state, appends outgoing messages and consumes the input. A worker can repeat after rollback. Durable inbox/task state and fallback polling allow progress after lost notifications.
- **Finding and limits** — Their banking case models one bank actor with account items. Notification-based operation reduces polling delay and the provisioned database can limit throughput. Exactly-once covers accepted internal messages and internal effects, with fair scheduling and eventual worker availability for liveness. External request and response loss is outside that guarantee.
- **Capstone connection** — Week07 and Week11 core, Week10 support. RQ1/RQ3. The Capstone tests external same-key delivery and lost HTTP response with `DurableKeys.cs`, `TransferService.cs`, T4/T7 and W2/W4. Internal message identity is a different unit from a client intent, so an actor inbox result supplies neither a HTTP guarantee nor a numerical benchmark here. [durable keys](../src/Capstone.Postgres/DurableKeys.cs) · [transfer service](../src/Capstone.Postgres/TransferService.cs) · [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P10

Stonebraker, M., Zhou, X., Kraft, P., & Li, Q. (2026). Consistency and correctness in data-oriented workflow systems. In *Proceedings of the Conference on Innovative Data Systems Research (CIDR '26).* [Official proceedings entry](https://www.vldb.org/cidrdb/papers/2026/p9-stonebraker.pdf)

- **Copy and access** — CIDR proceedings paper. Official programme dates the publication to 2026. The PDF front matter has a 2025 template year and DOI placeholder. PDF archived · `P10_Stonebraker_2026_DBOS.pdf` · 7 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/1XQL77Gxm0zpJ0MByiYhYty7RUieLZ0ey/view).
- **Read** — §4 (pp. 3–4), §§7.1–7.4 (p. 5), §§8–9 (pp. 6–7).
- **Question and method** — Recover longer workflows with durable steps and define atomicity, consistency, durability and correctness at workflow level. The prototype compares physical backout with saga compensation on PostgreSQL.
- **Finding and limits** — The e-commerce benchmark favoured physical backout at lower contention and compensation under hotspots or long steps. Some proposed consistency features are sketched. Workflow outcome, compensation and external services have their own boundaries.
- **Capstone connection** — Week07 support, Week11 core. RQ1/RQ2. Compare durable step identity and effect/result atomicity with T7/T11 and `DurableKeys.cs`. A savepoint within an open transaction differs from compensating committed steps. [durable keys](../src/Capstone.Postgres/DurableKeys.cs) · [transfer service](../src/Capstone.Postgres/TransferService.cs) · [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P11

Liu, S., Multazzu, L., Wei, H., & Basin, D. A. (2024). NOC-NOC: Towards performance-optimal distributed transactions. *Proceedings of the ACM on Management of Data, 2*(1), Article 9. [DOI 10.1145/3639264](https://doi.org/10.1145/3639264)

- **Copy and access** — ETH Zurich Research Collection cover, archive identifier 10.3929/ethz-b-000665216. Embedded ACM article layout and publication identifiers. PDF archived · `P11_Liu_2024_NOC_NOC.pdf` · 26 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/17sT_TSQqMQSJDoatVuXppg3dGLk52eVG/view).
- **Read** — §3 (pp. 7–10), §§4–5 (pp. 10–16), §§6–8 (pp. 17–23).
- **Question and method** — Separate communication costs from the isolation contract in partitioned data. NOC-NOC gives six read/write efficiency criteria, proves limits under stronger isolation and builds two algorithms for weaker specified guarantees.
- **Finding and limits** — RA-NOC2 and Eiger-NOC2 improved latency against their respective distributed baselines. Direct comparison would require accounting for differing commit protocols. The analysis focuses on one-shot reads/writes in a partitioned setting.
- **Capstone connection** — Week05 support. RQ1/RQ2. Explain why the transfer schema and safe row predicates specify a narrow correctness contract. Read T8 and the common SQL path before discussing stronger isolation as a different design. [schema](../src/Capstone.Postgres/Migrations/001_initial.sql) · [transfer service](../src/Capstone.Postgres/TransferService.cs) · [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) · [formal protocol](../docs/week04/Day01/)

### P12

Zhang, S., Soto, J., & Markl, V. (2024). A survey on transactional stream processing. *The VLDB Journal, 33*(2), 451–479. [DOI 10.1007/s00778-023-00814-z](https://doi.org/10.1007/s00778-023-00814-z)

- **Copy and access** — Springer published journal article, online 2023 and issue 2024. PDF archived · `P12_Zhang_2024_Transactional_Stream_Processing.pdf` · 29 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/1wr4SwNYq7SAOiQcvotytgTpcRuEAXqr4/view).
- **Read** — §§2.2–2.3 (pp. 3–5), §§3.1.2–3.1.4 (pp. 6–7), §§3.2.2, 3.2.4 and 3.3.3 (pp. 11–18).
- **Question and method** — Organise fragmented transactional stream-processing designs. The survey classifies transaction triggers and boundaries, state placement and reliability or delivery modes.
- **Finding and limits** — It documents trade-offs and differing definitions across architectures. This is a taxonomy and synthesis, with no matched benchmark directly testing this Capstone question.
- **Capstone connection** — Week04 core, Week11 support. RQ1. Use its boundary vocabulary to annotate validator, database transaction, key/ledger records and HTTP receipt on the architecture diagram. `TransferService.cs`, T7 and the W4 protocol demonstrate the distinction. [schema](../src/Capstone.Postgres/Migrations/001_initial.sql) · [transfer service](../src/Capstone.Postgres/TransferService.cs) · [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) · [formal protocol](../docs/week04/Day01/)

### P13

Tang, C., Wang, Z., Zhang, X., Yu, Q., Zang, B., Guan, H., & Chen, H. (2022). Ad hoc transactions in web applications: The good, the bad, and the ugly. In *Proceedings of the 2022 International Conference on Management of Data* (pp. 4–18). ACM. [DOI 10.1145/3514221.3526120](https://doi.org/10.1145/3514221.3526120)

- **Copy and access** — Author-formatted article with ACM DOI and copyright front matter. PDF archived · `P13_Tang_2022_Ad_Hoc_Transactions.pdf` · 15 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/1po70UtoS0Ux6EDEnGj5hi2udHosCGzeL/view).
- **Read** — §2 and Table 2 (pp. 2–3), §§3.4 and 4.1.2 (pp. 8–10), §5 and Fig. 3 (pp. 10–12).
- **Question and method** — Understand coordination expressed in application code. The study catalogues 91 cases in eight open-source web apps and examines correctness failures and selected performance cases.
- **Finding and limits** — The authors identified 53 correctness issues, with 33 confirmed by developers. Their examples show that separating validation from the protected write can permit races. Selected performance tests exclude validation-based implementations and the corpus is purposive.
- **Capstone connection** — Week03 core, Week05 core revisit. RQ1/RQ2. Use a guarded relative update in `TransferService.cs`, with T8 rollback on the second account. Compare OCC on/off without weakening the common baseline, and discuss the bounded gap rather than prevalence in all applications. [transfer service](../src/Capstone.Postgres/TransferService.cs) · Author-formatted article with ACM DOI and copyright front matter · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P14

Qi, S., Liu, X., & Jin, X. (2023). Halfmoon: Log-optimal fault-tolerant stateful serverless computing. In *Proceedings of the 29th ACM Symposium on Operating Systems Principles* (pp. 314–330). ACM. [DOI 10.1145/3600006.3613154](https://doi.org/10.1145/3600006.3613154)

- **Copy and access** — SOSP paper with ACM copyright and identifier. PDF archived · `P14_Qi_2023_Halfmoon.pdf` · 17 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/15ZyzrYCqRRIzK3Hv9EQXpCaT_5GkmIeU/view).
- **Read** — §§3–4 (pp. 4–8), §§6.2–6.3 (pp. 12–13), §7 discussion (p. 14).
- **Question and method** — Stateful function retries need deterministic effects, while logging every operation costs time and space. Halfmoon designs complementary protocols that avoid logging each read or each write and use versioned state or conditional writes.
- **Finding and limits** — Its AWS/serverless benchmarks show logging-cost reductions and workload-dependent benefits. Version retention, replay assumptions and recovery overhead qualify these benefits.
- **Capstone connection** — Week07 support, Week10 core. RQ1/RQ2. Connect the measured W1 key latency to uniqueness and durable completion work. This study does not isolate each SQL step's latency or implement Halfmoon’s operation log. [durable keys](../src/Capstone.Postgres/DurableKeys.cs) · [transfer service](../src/Capstone.Postgres/TransferService.cs) · [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P15

Cui, Z., Dou, W., Gao, Y., Yang, R., Zheng, Y., Song, J., Feng, Y., & Wei, J. (2025). Simple testing can expose most critical transaction bugs: Understanding and detecting write-specific serializability violations in database systems. *Proceedings of the VLDB Endowment, 18*(8), 2547–2560. [DOI 10.14778/3742728.3742747](https://doi.org/10.14778/3742728.3742747)

- **Copy and access** — PVLDB published article. PDF archived · `P15_Cui_2025_WriteCheck.pdf` · 14 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/1ZoV_lR4txgxCDYhSkOBicOyPBZF-mjBf/view).
- **Read** — §§2 and 5 (pp. 2–3 and 6–8), §§6.3–6.5 (pp. 9–12).
- **Question and method** — Expose engine defects using an independently derived oracle. WriteCheck compares final database states under concurrent and corresponding serial schedules for the specified write-only property.
- **Finding and limits** — The authors report 22 write-specific violations, including 11 confirmed new critical bugs. Their baseline write oracle excludes read-result errors and has assumptions about the writes and order. Those coverage limits inform how to label test evidence.
- **Capstone connection** — Week08 core, Week11 support. RQ1. `LedgerAuditor.cs` reconciles per-account balances, paired entries and effects by logical ID. `RunEvidence.cs` checks receipts. T1–T13 and the 160 formal runs test the API contract, distinct from testing DBMS serializability. [ledger auditor](../src/Capstone.Postgres/LedgerAuditor.cs) · [run audit and metrics](../experiments/Capstone.Experiments/RunEvidence.cs) · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### P16

Zhao, J., Liu, H., Zhang, S., Lu, H., Mao, Y., Duan, Z., Liao, X., & Jin, H. (2025). Towards high-performance transactional stateful serverless workflows with affinity-aware leasing. In *2025 USENIX Annual Technical Conference* (pp. 1535–1551). USENIX Association. [Official proceedings entry](https://www.usenix.org/conference/atc25/presentation/zhao-jianjun)

- **Copy and access** — USENIX proceedings PDF with cover. BibTeX 308594. PDF archived · `P16_Zhao_2025_RTSFaaS.pdf` · 18 pages · Relevant sections verified in this revision · [Drive PDF](https://drive.google.com/file/d/1__1tP5XJGA7atnYcyng3z7FFSvLGmWmW/view).
- **Read** — §3 and Fig. 3 (pp. 5–8), §4.3 (p. 10), §§5.2–5.4 (pp. 10–13).
- **Question and method** — Reduce remote state-access and validation costs. RTSFaaS assigns object leases using affinity and transfers them across workers with one-sided RDMA.
- **Finding and limits** — The authors observe benefits for measured workloads against their transactional FaaS baselines. Dependent reads require extra communication and heavily shared remote keys can bottleneck the single leaseholder.
- **Capstone connection** — Week03 and Week09 core, Week10 support. RQ2/RQ3. Use the skew/length discussion to motivate a controlled contrast and record the actual transfer retry cost. The single-host .NET/PostgreSQL API gives no evidence of RDMA leasing performance. [transfer service](../src/Capstone.Postgres/TransferService.cs) · USENIX proceedings PDF with cover. BibTeX 308594 · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### F01

Lee, C., Park, S. J., Kejriwal, A., Matsushita, S., & Ousterhout, J. (2015). Implementing linearizability at large scale and low latency. In *Proceedings of the 25th ACM Symposium on Operating Systems Principles* (pp. 71–86). ACM. [DOI 10.1145/2815400.2815416](https://doi.org/10.1145/2815400.2815416)

- **Copy and access** — Stanford-hosted author PDF corresponding to SOSP publication. Public author PDF: `RIFL.pdf` · 16 pages · Relevant sections verified in this revision · [Stanford PDF](https://web.stanford.edu/~ouster/cgi-bin/papers/rifl.pdf).
- **Read** — §3 (pp. 3–4), §§4.1–4.3 (pp. 5–6), §§5 and 7 (pp. 6–7 and 10–13).
- **Question and method** — Provide retry-safe RPC despite crashes and migration. RIFL pairs a client ID and sequence number, commits completion records atomically with effects, and locates the record on retry. Client acknowledgements and leases delimit retention.
- **Finding and limits** — Their low-overhead evaluation is based on RAMCloud and its transport. After expiry some outcomes can remain ambiguous. The proof obligations include migration and retention beyond this project.
- **Capstone connection** — Week07 support, Week12 core. RQ1. Walk a key through commit, matching HTTP replay and the bounded lookup after uncertainty. `DurableKeys.cs`, T7/T12 and W4 demonstrate the local case. [durable keys](../src/Capstone.Postgres/DurableKeys.cs) · [transfer service](../src/Capstone.Postgres/TransferService.cs) · [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)

### F02

Zhang, H., Cardoza, A., Chen, P. B., Angel, S., & Liu, V. (2020). Fault-tolerant and transactional stateful serverless workflows. In *14th USENIX Symposium on Operating Systems Design and Implementation* (pp. 1187–1204). USENIX Association. [Official proceedings entry](https://www.usenix.org/conference/osdi20/presentation/zhang-haoran)

- **Copy and access** — USENIX proceedings PDF with cover. BibTeX 258880. Public proceedings PDF: `Beldi.pdf` · 19 pages · Relevant sections verified in this revision · [USENIX PDF](https://www.usenix.org/system/files/osdi20-zhang_haoran.pdf).
- **Read** — Intent and operation logs (pp. 5–8), invocation and log retention (pp. 9–10), transactions (pp. 11–12), evaluation (pp. 13–15).
- **Question and method** — Recover stateful serverless functions spanning data owners. Beldi identifies intents and steps, logs operation outcomes for replay and uses collectors and transactional primitives to finish work safely.
- **Finding and limits** — Evaluation on AWS Lambda and DynamoDB covers three application workflows and quantifies storage, access and logging overhead. Supported operations, transaction participation and retention assumptions define the guarantee.
- **Capstone connection** — Week12 core, Week07 support. RQ1/RQ2. Compare step-level replay with one atomic HTTP intent receipt. T7 and T12 distinguish response delivery and uncertain commit in `TransferService.cs`; retained archives test that local boundary. [durable keys](../src/Capstone.Postgres/DurableKeys.cs) · [transfer service](../src/Capstone.Postgres/TransferService.cs) · [recovery tests](../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs) · [published analysis](../docs/week04/Day04/04_统计分析与研究发现_CN.txt)
