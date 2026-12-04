# Weekly research plan

**Week09** · 11–17 Jan 2027 · Holiday / Self-directed Research

Independent study for the [Week10 consolidated review](../week10/). No supervisor meeting this week.

## Weekly objectives

Explain the comparison unit, matched randomisation and precision rule. Review the Pilot recovery and demonstrate a path from a formal result to its run inputs.

## Relevant existing implementation

The runner separates the Pilot and Formal plans, verifies each starting state, records client and database evidence, and saves a checkpoint per study. The precision calculator uses the five valid Pilot blocks.

## Required reading

Read [P05 MD-ACC](../LITERATURE_GUIDE.md#p05), PDF pp. 7–9, 12–14 and 24–26, for measured contention and adaptation. Revisit [P16 RTSFaaS](../LITERATURE_GUIDE.md#p16), pp. 10–13, on skew and architecture limits. [P04](../LITERATURE_GUIDE.md#p04) motivates quantifying contention at abstract level. Use the frozen protocol for the actual hotspot, arrival and repeat assignment.

For Week10, trace a shared seed and the W2/W4 matching to the formal plan. Use the five valid Pilot blocks to explain the precision calculation. Show how the Formal ten blocks produce 160 valid runs and why the 60-second measurement window defines the comparison.

[Pilot report](../../docs/week03/Day06/06_Pilot实验与精度评估_CN.txt), [Formal protocol](../../docs/week04/Day01/01_正式实验协议_CN.txt), and the [experimental methodology report](02_Pilot_and_Formal_Experimental_Methodology_EN.docx).

## Source code references

[WorkloadPlan](../../experiments/Capstone.Experiments/WorkloadPlan.cs), [ExperimentRunner](../../experiments/Capstone.Experiments/ExperimentRunner.cs), [PilotPrecision](../../experiments/Capstone.Experiments/PilotPrecision.cs), [FormalFreeze](../../experiments/Capstone.Experiments/FormalFreeze.cs), [restore_evidence](../../experiments/analysis/restore_evidence.py).

## Learning activities

1. Identify the sixteen cells in one complete block and check which seeds and settings are matched.
2. Follow the invalid Pilot block 4 first attempt and the rerun through the checkpoint and manifest. Recreate the sample size reasoning using the archived summary.
3. Trace one published estimate from a block and scenario to the matching Formal manifest entry. Use a separate path for any local evidence restoration.

## Evidence to review

[Pilot precision data](../../docs/week03/Day06/Pilot_Precision.json), [first Formal manifest](../../docs/week04/Day02/Formal_Batch1_Manifest.json), and [final Formal manifest](../../docs/week04/Day03/Formal_Dataset_Manifest.json).

## Self-assessment questions

1. Why are the ten complete blocks the inferential units?
2. What makes a Pilot block invalid, and where is the attempt kept?
3. Does the precision threshold tell us whether a small effect matters operationally?

## Actual progress to be recorded

Complete after the work takes place.

| Field | Student record |
|---|---|
| Date and time spent | |
| Sources read and walkthrough or verification performed | |
| Evidence link or notes | |
| What I can explain and what I still need to check | |
| Question to take to Week10 | |
