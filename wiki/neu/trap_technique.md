---
title: TRAP Technique
course: neu
tags: [methods, activity-labeling, exam-relevant]
sources: [MCB161_Practice_Exam.md, MCB161_Practice_Exam_KEY.md]
confidence: low
last_updated: 2026-04-06
---

## Definition
Targeted Recombination in Active Populations — a genetic technique that permanently labels neurons that are active during a specific, experimenter-defined time window by requiring the coincidence of two signals.

## Core Explanation
TRAP uses a clever two-signal AND gate:

1. **Signal 1 — Neural activity**: Activity induces expression of the immediate early gene **Fos**, which drives production of **CreER** (a tamoxifen-dependent Cre recombinase). CreER is produced but stays in the cytoplasm — it cannot enter the nucleus without tamoxifen.

2. **Signal 2 — Tamoxifen injection**: The experimenter injects tamoxifen at the precise time window of interest. Tamoxifen allows CreER to translocate to the nucleus.

3. **AND gate**: Only neurons that are both (a) active (producing CreER via Fos) AND (b) exposed to tamoxifen (allowing nuclear entry) will have Cre recombinase in the nucleus. Cre then permanently activates a reporter gene (e.g., GFP, tdTomato), permanently labeling those neurons.

Because the label is permanent (genomic recombination), these neurons can be identified and studied long after the labeling event.

## Key Facts / Equations
- Two signals must coincide: neural activity + tamoxifen
- Activity drives Fos -> CreER production
- Tamoxifen brings CreER to nucleus
- Cre permanently labels active neurons (genomic change)
- Time window defined by tamoxifen clearance (~hours)

## Connections
- [[genetic_expression_systems]] — TRAP uses Cre/loxP system
- [[optogenetics]] — can be combined with TRAP to later manipulate labeled neurons

## Exam Relevance
Practice exam Q2: "Explain how TRAP allows permanent labeling... What two signals must coincide?" Answer: neural activity (Fos -> CreER) + tamoxifen (nuclear translocation).

## Common Mistakes
*(to be filled in during study sessions)*
