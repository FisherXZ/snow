---
title: Direction Selectivity in the Retina (Starburst Amacrine Cells)
course: neu
tags: [vision, retina, computation, exam-relevant]
sources: [MCB161_Practice_Exam.md, MCB161_Practice_Exam_KEY.md]
confidence: low
last_updated: 2026-04-06
---

## Definition
Starburst amacrine cells (SACs) compute direction of motion in the retina by preferring centrifugal motion along their dendrites and forming asymmetric inhibitory connections onto direction-selective ganglion cells (DSGCs).

## Core Explanation
Direction selectivity is computed surprisingly early — right in the retina. The mechanism:

1. **SAC dendrites prefer centrifugal motion** (motion from cell body outward along the dendrite). This happens because bipolar cell inputs along a SAC dendrite have a pattern of **delays** — motion in the preferred (centrifugal) direction produces a large summed EPSP (inputs arrive synchronously), while motion in the opposite direction produces smaller, temporally dispersed EPSPs.

2. **Asymmetric inhibitory connections**: SACs form inhibitory (GABAergic) connections onto direction-selective ganglion cells (DSGCs). Critically, these connections are **asymmetric** — SAC dendrites pointing in the null direction of a DSGC inhibit that DSGC. So when motion occurs in the null direction, the SAC is activated and inhibits the DSGC. When motion occurs in the preferred direction, those SAC dendrites are not activated, so the DSGC responds freely.

## Key Facts / Equations
- SACs prefer centrifugal motion (outward along dendrite)
- Mechanism: pattern of delays in bipolar cell inputs
- SACs form asymmetric GABAergic connections onto DSGCs
- SACs inhibit DSGCs for null-direction motion
- This creates direction-selective responses in the retina (before LGN or cortex)

## Connections
- [[retina]] — computation happens in inner retina
- [[center_surround_receptive_fields]] — another retinal computation
- [[motion_perception]] — direction selectivity is fundamental to motion processing

## Exam Relevance
Practice exam Q4: "Describe how SACs contribute to direction selectivity. Why do SAC dendrites prefer centrifugal motion?" Must explain delay pattern and asymmetric inhibition.

## Common Mistakes
*(to be filled in during study sessions)*
