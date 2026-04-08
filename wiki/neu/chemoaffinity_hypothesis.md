---
title: Chemoaffinity Hypothesis and Visual Wiring
course: neu
tags: [development, wiring, vision, exam-relevant]
sources: [MCB161_Practice_Exam.md, MCB161_Practice_Exam_KEY.md, lecture6_wiring_2026.pdf]
confidence: low
last_updated: 2026-04-06
---

## Definition
Sperry's hypothesis that retinal ganglion cell axons find their targets in the tectum via molecular labels (chemoaffinity), not experience — demonstrated by the salamander eye rotation experiment.

## Core Explanation
**The genomic bottleneck:** The human genome (~750 MB) is at least 5 orders of magnitude too small to specify all ~10^14 synaptic connections. Therefore, the genome must encode **rules** for wiring, not explicit connection maps.

**Sperry's salamander experiment:**
1. Cut the optic nerve and rotated the eye 180 degrees
2. Allowed the nerve to regenerate
3. Result: vision was restored but **inverted** — the salamander snapped in the wrong direction
4. Implication: RGC axons carry specific positional identity and return to their original targets regardless of eye orientation — supporting chemoaffinity

**Molecular mechanism: EphA/ephrin-A gradients**
- **EphA receptors** on RGC axons: gradient from temporal (high) to nasal (low) retina
- **Ephrin-A ligands** in tectum: gradient from posterior (high) to anterior (low)
- EphA-ephrin-A interactions are **repulsive**
- Temporal RGC axons (high EphA) are repelled from posterior tectum (high ephrin-A) -> project to anterior tectum

**Stripe assay evidence:**
- Temporal retinal axons lost selectivity when **posterior** (not anterior) tectal membranes were heated
- Conclusion: temporal axons are normally **repelled by posterior** tectum

**Isl2/EphA3 knock-in experiment:**
- Added extra EphA3 to ~40% of RGCs, creating two interleaved populations
- Result: two separate maps formed on tectum
- Demonstrates that **relative** (not absolute) EphA expression determines targeting

## Key Facts / Equations
- Genome too small by 5 orders of magnitude to specify all connections
- Sperry experiment: rotated eye -> inverted vision -> chemoaffinity
- EphA (RGC: temporal>nasal) repelled by ephrin-A (tectum: posterior>anterior)
- Stripe assay: heated posterior membranes -> temporal axons lost selectivity -> repulsion
- Isl2/EphA3: relative expression matters, not absolute levels

## Connections
- [[retina]] — source of RGC axons
- [[retinotopic_map]] — the map that chemoaffinity helps build
- [[hebbian_learning]] — refines the rough chemoaffinity map
- [[critical_period]] — experience-dependent refinement after chemoaffinity

## Exam Relevance
- Practice exam Q6: genomic bottleneck (2 pts)
- Q6: Sperry's experiment — describe, result, conclusion (3 pts)
- Q6: stripe assay — posterior membranes heated, temporal axons repelled by posterior (2 pts)
- Q6: EphA/ephrin-A gradients and repulsion (2 pts)
- Q6: Isl2/EphA3 — relative vs absolute expression (2 pts)

## Common Mistakes
*(to be filled in during study sessions)*
