---
title: Hebbian Learning
course: neu
tags: [plasticity, development, learning-rule, exam-relevant]
sources: [MCB161_Practice_Exam.md, MCB161_Practice_Exam_KEY.md, lecture6_wiring_2026.pdf]
confidence: low
last_updated: 2026-04-06
---

## Definition
"Neurons that fire together, wire together" — if neuron A consistently causes neuron B to fire, the A->B synapse is strengthened; uncorrelated firing leads to synapse weakening.

## Core Explanation
Hebb's rule is the foundational principle of activity-dependent synaptic plasticity:

**The rule:** If firing in neuron A consistently causes firing in neuron B, the A->B synapse will be strengthened. Conversely, if A and B fire independently (uncorrelated), the synapse weakens.

**Application to retinotopic map formation:**
1. **Retinal waves** produce correlated activity among neighboring RGCs (nearby cells fire together)
2. Neighboring axons A and B fire together -> their synapses onto shared target neurons in the tectum are **strengthened** (Hebbian potentiation)
3. Distant axon C fires independently (uncorrelated with A and B) -> its synapses onto the same target are **weakened**
4. Result: nearby RGCs end up connected to nearby tectal neurons, refining the retinotopic map

This mechanism refines the rough map laid down by chemoaffinity cues (EphA/ephrin-A gradients) into a precise retinotopic map.

## LTP Mechanism (NMDA-dependent)
NMDA receptors are **coincidence detectors**: at rest, Mg²⁺ blocks the channel even when glutamate binds. Relief requires *both* glutamate (presynaptic) and postsynaptic depolarization simultaneously. <!-- source: INFERRED — synthesized from course lectures + Wang 1995 -->

When synapses A and B fire synchronously onto neuron C:
- EPSPs summate → enough depolarization to expel Mg²⁺
- NMDA opens at both synapses → Ca²⁺ influx at both
- Ca²⁺ activates **CaMKII** → AMPA receptors phosphorylated and inserted → **LTP**

## LTD Mechanism (NMDA-dependent)
Same NMDA receptor, different Ca²⁺ dose: <!-- source: INFERRED — synthesized from course lectures + Wang 1995 -->

When inputs arrive **asynchronously** (>20 ms apart):
- EPSPs arrive alone, no summation → Mg²⁺ block holds → only a small Ca²⁺ trickle through NMDA
- Small/slow Ca²⁺ preferentially activates **phosphatases** (PP1, calcineurin)
- AMPA receptors dephosphorylated → **internalized** (removed from membrane) → **LTD**

**The Ca²⁺ amplitude rule:**
| Ca²⁺ signal | Enzyme | AMPAR change | Result |
|---|---|---|---|
| Large, fast (synchronous) | CaMKII (kinase) | Inserted | LTP |
| Small, slow (asynchronous) | PP1/calcineurin (phosphatase) | Internalized | LTD |

## Key Facts / Equations
- "Neurons that fire together, wire together" (Hebb, 1949)
- Correlated activity → LTP (synapse strengthening)
- Uncorrelated activity → LTD (synapse weakening)
- Coincidence window: **~20 ms** (governed by EPSP summation / membrane time constant)
- NMDA receptor is the molecular coincidence detector — requires both ligand AND depolarization
- Retinal waves provide correlated activity among neighboring RGCs
- Hebbian learning + retinal waves → retinotopic map refinement

## Connections
- [[chemoaffinity_hypothesis]] — provides initial rough map that Hebbian learning refines
- [[critical_period]] — Hebbian plasticity is especially strong during critical period
- [[v1]] — ocular dominance column formation involves Hebbian competition
- [[retinotopic_map]] — refined by Hebbian learning

## Exam Relevance
Practice exam Q6: "State Hebb's rule in one sentence. Explain how Hebbian learning + retinal waves explain retinotopic map formation." (3 pts)

## Common Mistakes
*(to be filled in during study sessions)*
