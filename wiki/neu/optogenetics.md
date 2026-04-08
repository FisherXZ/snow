---
title: Optogenetics
course: neu
tags: [methods, manipulation, exam-relevant]
sources: [MCB161_Practice_Exam.md, MCB161_Practice_Exam_KEY.md, Lecture2_methods_DYT.pdf]
confidence: low
last_updated: 2026-04-06
---

## Definition
A technique that uses genetically encoded light-sensitive ion channels/pumps to activate or silence specific neurons with millisecond temporal precision.

## Core Explanation
Optogenetics combines genetics (express a light-sensitive protein in target neurons) with optics (deliver light to control those neurons). The key proteins:

- **Channelrhodopsin-2 (ChR2)**: a light-gated **cation** channel from algae. Blue light opens it, allowing cations in, **depolarizing** (activating) the neuron.
- **Halorhodopsin (NpHR)**: a light-driven **chloride** pump. Yellow light activates it, pumping chloride in, **hyperpolarizing** (silencing) the neuron.

The protein is expressed in target neurons using genetic systems (GAL4/UAS in flies, Cre/loxP in mice). Light is delivered via fiber optics implanted in the brain.

## Key Facts / Equations
- ChR2 = cation channel (NOT chloride) — blue light — activates neurons
- Halorhodopsin = chloride pump — yellow light — silences neurons
- Millisecond temporal precision (advantage over DREADDs)
- Requires light delivery hardware (fiber optics) — a disadvantage vs DREADDs

## Connections
- [[dreadds]] — complementary manipulation technique
- [[genetic_expression_systems]] — needed to target ChR2/NpHR to specific cells
- [[model_organisms]] — requires genetic access
- [[trap_technique]] — another genetic manipulation approach

## Exam Relevance
- Practice exam Q2 True/False: "ChR2 opens a light-gated chloride channel" — FALSE (it's a CATION channel)
- Q2: compare optogenetics vs DREADDs — optogenetics has millisecond precision; DREADDs need no hardware, last hours

## Common Mistakes
*(to be filled in during study sessions)*
