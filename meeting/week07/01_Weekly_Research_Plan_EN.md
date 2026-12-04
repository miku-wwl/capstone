# Weekly research plan

**Week07** · 28 Dec 2026–3 Jan 2027 · Holiday / Self-directed Research

Independent study for the [Week10 consolidated review](../week10/). No supervisor meeting this week.

## Weekly objectives

Follow one logical intent across two HTTP attempts. Explain key scope and fingerprint, when the ledger and outcome become durable, and how ambiguous commit is handled.

## Relevant existing implementation

C and D claim a key scoped to the lab tenant and endpoint inside the business transaction. The final record can identify a committed transfer or a cached deterministic rejection. A recovery lookup checks this record through a fresh connection.

## Required reading

Read [P07 Flux](../LITERATURE_GUIDE.md#p07), PDF pp. 5–7 and 11–13, for retry-observability and verification scope. Read [P09 Histrio](../LITERATURE_GUIDE.md#p09), pp. 3–4, 6–10, 13–14 and 18, for actor messages, atomic processing and the banking case. Mark where Histrio's internal semantics end and external HTTP loss begins. RIFL and Beldi supply optional context on identity and replay.

For Week10, trace a same-key request from acquisition to committed receipt, then reproduce the reasoning from T7 to W4. Use the W2/W4 duplicates in A/B versus C/D to explain how the local API guards a client intent. Identify separately a key claim racing with another attempt and a response being lost after commit.

[Week03 durable-key evidence](../../docs/week03/Day04/04_幂等与事务恢复验证_CN.txt), the [recovery report](02_Persistent_Idempotency_and_Recovery_EN.docx), and the [literature synthesis on retry](../../docs/week02/v1.2/Day02/02_批判性文献综述_CN.txt).

## Source code references

[DurableKeys](../../src/Capstone.Postgres/DurableKeys.cs#L9-L78), [claim, savepoint, commit and recovery](../../src/Capstone.Postgres/TransferService.cs#L74-L195), [idempotency tests](../../tests/Capstone.IntegrationTests/IdempotencyRecoveryTests.cs).

## Learning activities

1. Draw the owner and waiter sequence for owner commit, owner rollback and key lock timeout.
2. Trace a changed amount under the same key and a deterministic rejection after the first account write.
3. Compare the verified post-commit HTTP response loss path with an unknown commit signal that yields no readable completed key.

## Evidence to review

T4, T5, T6, T7, T11, T12 and T13 in the [original acceptance record](../../docs/week03/Day05/05_正确性与故障注入验收_CN.txt). Follow the transfer ID and the key record separately.

## Self-assessment questions

1. What does the scope plus fingerprint protect?
2. Which effects survive a rollback to the savepoint?
3. What may the service say when a completed record cannot be observed?

## Actual progress to be recorded

Complete after the work takes place.

| Field | Student record |
|---|---|
| Date and time spent | |
| Sources read and walkthrough or verification performed | |
| Evidence link or notes | |
| What I can explain and what I still need to check | |
| Question to take to Week10 | |
