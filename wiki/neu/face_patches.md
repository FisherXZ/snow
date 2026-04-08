---
title: Face Patches and Face Processing
course: neu
tags: [vision, faces, IT-cortex, exam-relevant]
sources: [MCB161_Practice_Exam.md, MCB161_Practice_Exam_KEY.md, lecture8_objectrecognition_ver2-1.pdf]
confidence: low
last_updated: 2026-04-06
---

## Definition
Six interconnected face-selective cortical patches in the macaque temporal lobe (PL, ML, MF, AL, AM, AF) that form a hierarchical processing network transforming view-dependent representations into view-invariant identity codes.

## Core Explanation
**The six patches:** PL, ML, MF, AL, AM, AF
- Discovered using fMRI — regions that respond more to faces than other objects
- Connectivity mapped by microstimulation + simultaneous fMRI (Moeller et al., 2008)

**Hierarchical transformation:**
- **Posterior patches (ML, MF):** neurons are view-tuned — they respond to faces at specific angles
- **Anterior patches (AM):** neurons are view-invariant — respond to face identity regardless of viewing angle
- Moving from posterior to anterior = increasing view invariance

**The axis code for face identity:**
- Faces are parameterized in a 50-dimensional face space:
  - 25 **shape features** (spacing of landmarks: eye positions, nose width, etc.)
  - 25 **appearance features** (texture/pigmentation map)
- Each face cell responds as a linear function of a face's position along a specific axis in this space:
  - response = s1*feature1 + s2*feature2 + ... + s50*feature50
- Each cell has a "preferred axis" with ramp-shaped (linear) tuning along that axis
- ~200 cells provide enough axes to decode all 50 dimensions and reconstruct any face

## Key Facts / Equations
- 6 face patches: PL, ML, MF, AL, AM, AF
- 50-dimensional face space: 25 shape PCs + 25 appearance PCs
- Face cell response = linear weighted sum of 50 features
- ~200 cells sufficient for full face reconstruction
- Posterior = view-tuned; Anterior = view-invariant

## Connections
- [[object_recognition]] — face patches are part of IT cortex
- [[face_space]] — the 50-dimensional parametric representation
- [[dorsal_ventral_streams]] — face processing is in ventral stream

## Exam Relevance
- Practice exam Q8: number of face patches (6) and names (PL, ML, MF, AL, AM, AF)
- Q8: axis code explanation — linear response, weighted sum of features, population decoding
- Q8: 50-d face space — 25 shape + 25 appearance
- Q8: connectivity discovery method — microstimulation + fMRI

## Common Mistakes
*(to be filled in during study sessions)*
