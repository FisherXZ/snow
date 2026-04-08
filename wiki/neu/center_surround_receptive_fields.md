---
title: Center-Surround Receptive Fields
course: neu
tags: [vision, retina, receptive-fields, exam-relevant]
sources: [MCB161_Practice_Exam.md, MCB161_Practice_Exam_KEY.md]
confidence: low
last_updated: 2026-04-06
---

## Definition
A receptive field organization where the center and surround respond oppositely to light (e.g., ON-center/OFF-surround), built by direct and indirect pathways in the retina.

## Core Explanation
Center-surround receptive fields are the fundamental unit of spatial processing in the retina. They are constructed by two pathways:

**Direct pathway (center response):**
- Photoreceptors -> bipolar cells -> RGCs
- For an ON-center cell: light in the center excites the RGC via ON bipolar cells
- This establishes the center response

**Indirect pathway (surround response):**
- Photoreceptors -> horizontal cells -> neighboring bipolar cells
- Horizontal cells provide **lateral inhibition**: they collect signals from surrounding photoreceptors and inhibit bipolar cells in the center
- This creates the antagonistic surround: light in the surround suppresses the center response

The result: the cell responds best to light spots matching the center size, and is suppressed by uniform illumination. This computes **local contrast** rather than absolute brightness.

## Key Facts / Equations
- ON-center/OFF-surround: excited by light in center, inhibited by light in surround
- OFF-center/ON-surround: the inverse pattern
- Direct pathway = center; Indirect pathway (via horizontal cells) = surround
- Horizontal cells provide lateral inhibition
- Center-surround RFs extract contrast, not absolute luminance
- Found in RGCs and LGN neurons

## Connections
- [[retina]] — where center-surround RFs are built
- [[horizontal_cells]] — mediate the surround via lateral inhibition
- [[lgn]] — LGN neurons also have center-surround RFs
- [[orientation_selectivity]] — V1 builds orientation selectivity from center-surround inputs
- [[webers_law]] — both extract contrast rather than absolute intensity

## Exam Relevance
Practice exam Q4: "Explain how center-surround receptive fields are built. Describe the direct pathway (bipolar cells) and indirect pathway (horizontal cells)." Must describe both pathways and how they create antagonistic center vs surround.

## Common Mistakes
*(to be filled in during study sessions)*
