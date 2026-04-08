---
title: Cortical Plasticity — Timing-Dependent Map Reorganization
course: neu
tags: [plasticity, somatosensory, hebbian, LTP, LTD, exam-relevant]
sources: [03_13 Wang Merzenich Discussion Slides.pdf, Wang Merzenich Jenkins Science 1995.pdf]
confidence: medium
last_updated: 2026-04-08
---

## Definition
Cortical sensory maps reorganize based on the *temporal correlation statistics* of sensory inputs — inputs that arrive synchronously merge their cortical representations; inputs that arrive asynchronously segregate. <!-- source: EXTRACTED from "Wang Merzenich Jenkins Science 1995.pdf" -->

## Core Explanation

### General Principle
Somatotopic maps in S1 (Area 3b) are not hardwired. They are continuously maintained by patterns of activity from the periphery. The key variable is **timing**: inputs that co-activate cortical neurons within ~20 ms become integrated; inputs that arrive asynchronously become segregated. This follows directly from Hebbian/NMDA-dependent plasticity rules.

### Wang et al. 1995 — The Canonical Experiment

**Animal:** Adult owl monkey (Aotus nancymai), Area 3b, hand zone.

**Manipulation — Two-bar behavioral training task:** <!-- source: EXTRACTED from "Wang Merzenich Jenkins Science 1995.pdf" -->
- Monkeys held a handgrip with two tactile stimulation bars
- **Bar 1** stimulated the distal phalanges (fingertips) of D2, D3, D4 **simultaneously**
- **Bar 2** stimulated the proximal/middle phalanges of the same three digits
- The bars alternated with interstimulus intervals of 200–300 ms
- Monkeys performed 300–500 trials/day for 4–6 weeks (to >80–90% correct)

**What this created (the key statistical manipulation):**
| Input pairing | Timing | Hebbian prediction |
|---|---|---|
| D2 distal + D3 distal + D4 distal (same bar) | Synchronous | LTP → representations merge |
| D2 distal + D2 proximal (opposite bars) | Asynchronous, 200–300 ms gap | LTD → representations segregate |

This *reversed* the natural statistics of hand use: normally, adjacent fingers are decorrelated but distal-proximal surfaces of one finger are co-activated together.

### Results — Receptive Fields

**Normal Area 3b:** Neurons have small, single-digit RFs. Two-digit RFs rare; three-digit RFs never seen in center of hand zone. <!-- source: EXTRACTED from "Wang Merzenich Jenkins Science 1995.pdf" -->

**After training:** 44–56% of neurons in the D2/D3/D4 zone had **multi-digit receptive fields (mRFs)** responding to 2 or 3 trained fingertips. <!-- source: EXTRACTED from "Wang Merzenich Jenkins Science 1995.pdf" -->

Key properties of mRF neurons:
- Each trained digit component (D2, D3, or D4 alone) drove the neuron with **equal spike rate and nearly identical latency** — genuine coincident-input integration, not spillover <!-- source: EXTRACTED from "Wang Merzenich Jenkins Science 1995.pdf" -->
- Untrained adjacent digits D1 and D5 did **not** drive mRF neurons — the effect was specific to synchronously-trained inputs
- Neurons at distant cortical sites within the mRF zone had **virtually identical RFs** — the normal topographic gradient collapsed; moving the electrode across the merged zone, the RF did not shift

### Results — The Map (Fig. 1d, Fig. 3)

Three zones emerged in the reorganized map: <!-- source: EXTRACTED from "Wang Merzenich Jenkins Science 1995.pdf" -->

1. **Distal mRF zone**: Large continuous region where all neurons respond to distal D2+D3+D4. Digit boundaries completely dissolved.
2. **Proximal mRF zone**: Separate large zone with mRFs on proximal/middle phalanges of D2+D3+D4. Also merged across digits.
3. **Dorsal hand band** (new, not seen in controls): Band of neurons with dorsal (hairy) skin RFs emerged *between* the two mRF zones — representing skin that was never trained. Emerged because dorsal skin was always asynchronously stimulated relative to everything else.

**Bidirectional reorganization:**
- Cross-finger synchrony → **integration** (distal D2/D3/D4 merged)
- Within-finger asynchrony → **segregation** (distal-proximal split wider than normal)

### Critical Control — Thalamus (VPL, Fig. 4)

Recordings from VPL (ventroposterior lateral nucleus — primary thalamic somatosensory relay): <!-- source: EXTRACTED from "Wang Merzenich Jenkins Science 1995.pdf" -->
- **All 99 sampled VPL neurons had single-digit RFs**
- No mRFs, no dorsal band, no reorganization
- **Conclusion: plasticity is cortical in origin.** The thalamus sends normal, segregated digit signals; the cortex integrates or segregates them based on temporal correlation.

## Mechanism — How Synaptic Changes Produce Map Reorganization

**Synchrony → LTP → merged representation:**
Bar 1 fires D2/D3/D4 distal inputs simultaneously → thalamocortical axons converge onto overlapping Area 3b neurons → EPSP summation → Mg²⁺ expelled from NMDA receptors → Ca²⁺ influx → CaMKII → AMPAR insertion → LTP at all three input synapses → neurons become tuned to the full D2+D3+D4 ensemble (mRF).

**Asynchrony → LTD → increased segregation:**
Bars alternate 200–300 ms apart → distal and proximal inputs arrive at different times → no summation → Mg²⁺ block holds → small Ca²⁺ trickle → phosphatase activation (PP1/calcineurin) → AMPAR internalization → LTD → neurons stop integrating distal and proximal signals → representations more separated than normal.

## Key Facts

- Cortical plasticity is driven by **timing** of inputs, not just which inputs or how often <!-- source: EXTRACTED from "Wang Merzenich Jenkins Science 1995.pdf" -->
- Relevant coincidence window: **~20 ms** (governs NMDA Mg²⁺ relief via EPSP summation)
- Plasticity is **bidirectional**: synchrony integrates, asynchrony segregates
- The thalamus does not reorganize — effect is cortical
- Normal hand use: adjacent fingers decorrelated, distal-proximal correlated → explains why normal map has segregated digits but continuous within-digit representation
- mRF neurons fire with **equal latency** to each component digit — latency is a signature of genuine coincident integration vs. spillover
- Dorsal skin band is a negative-space artifact — what was never synchronously stimulated gets its own zone

## Connections
- [[hebbian_learning]] — NMDA coincidence detection is the molecular mechanism
- [[touch_somatosensory]] — Area 3b somatotopic map is the substrate
- [[critical_period]] — adult plasticity shown here; critical periods amplify same mechanism
- [[oscillations]] — temporal coincidence window (~20 ms) is set by membrane time constants

## Exam Relevance
Discussion session (03_13 Wang Merzenich). Key testable:
- The two-bar experiment design and what temporal statistics it created
- Bidirectional result: synchrony→merge, asynchrony→segregate
- mRF properties (equal latency/strength per component, D1/D5 not responsive)
- Thalamus control and what it proves (cortical origin)
- NMDA mechanism for why synchrony produces LTP

## Common Mistakes
- The manipulation is a **behavioral training task**, not surgical (not digit suturing/fusing — that was earlier Merzenich work referenced in the paper's introduction)
- "All component digits drive equally" refers to the trained digits *within* the mRF — D1/D5 are a separate observation (they don't drive mRF neurons at all)
- The dorsal band is not a trained region — it emerged because that skin was *asynchronous* relative to everything else, not because it was directly strengthened
