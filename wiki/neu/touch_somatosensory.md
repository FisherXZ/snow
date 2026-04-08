---
title: Touch and Somatosensory System
course: neu
tags: [somatosensory, touch, receptors, exam-relevant]
sources: [02_23 Touch 1.pdf, 02_25 Touch 2.pdf, NEU_100B_EXAM2_flashcards.md, NEU100B_Midterm2_Study_v2.html]
confidence: medium
last_updated: 2026-04-07
---

## Definition
The somatosensory system processes touch, pressure, vibration, and proprioception through specialized mechanoreceptors in the skin, relaying information via the dorsal column-medial lemniscal pathway to primary somatosensory cortex (S1).

## Core Explanation

**Somatosensation** encompasses all sensory input from skin and muscles, with four submodalities:
- **Touch** (mechanosensation) -- pressure, vibration, hair motion
- **Nociception** -- pain and itch
- **Thermosensation** -- hot and cold
- **Proprioception** -- body/limb position in space (from muscles/joints)

Note: visceral pain/distension is part of **interoception**, not somatosensation (professor emphasized this distinction).

Each submodality is carried by a different class of **dorsal root ganglion (DRG) neuron** with specific **transduction channels** in its sensory ending. These channels convert physical stimuli to depolarization.

**Piezo2 — mechanotransduction in detail:**
- Homotrimeric structure: 3 identical subunits arranged like propeller blades, each with ~38 transmembrane segments (one of the largest known ion channels)
- The blades are embedded in the lipid bilayer and curve upward; when membrane is flat → blades hold central pore closed
- When membrane deforms (bends/stretches) → blades flatten → mechanical force transmitted directly to pore → opens in **microseconds**
- Passes Na⁺ and Ca²⁺ inward → depolarizes cell → triggers AP if threshold (~−55 mV) crossed
- Expressed in: Merkel cells (SA1), Meissner corpuscles (RA1), Pacinian corpuscles (RA2), proprioceptive endings
- **Why SA1 fires sustained vs RA1 fires only at onset** — same Piezo2 channel, different structural context:
  - SA1/Merkel: stiff disk-shaped cell body sits tightly against dermis; stays deformed under maintained pressure → continuous Piezo2 activation → sustained firing
  - RA1/Meissner: elastic lamellar capsule redistributes force over time; even under maintained pressure the mechanical deformation at the membrane equilibrates → Piezo2 closes → firing stops until change
- **Clinical:** Piezo2 loss-of-function mutation = no light touch, no proprioception (can't walk without looking at feet), Braille impossible
- **Diabetic neuropathy:** Piezo2-expressing Merkel endings degenerate early → impaired fine touch discrimination

**Transduction proteins by modality (from lecture):**
| Modality | Physical Stimulus | Transduction Protein |
|---|---|---|
| Touch | Membrane deformation | **Piezo2** (mechanically gated) |
| Hot/cold | Temperature | TRPV1, TRPM8 |
| Itch | Pruritogens | MRGPR, H1R, other GPCRs |
| Pain (mechanical) | Strong deformation | Mechanosensitive channel |
| Pain (chemical) | Tissue damage | Ligand-gated ion channels |
| Pain (heat) | High temperature | TRPV1 |

**Touch receptor classification (two axes):**

*By sensitivity:*
- **Low-threshold mechanoreceptors (LTMRs)** -- very sensitive, for normal touch
- **High-threshold mechanoreceptors (HTMRs)** -- less sensitive, for pain

*By dynamics:*
- **Slowly adapting (SA)** -- sustained firing during maintained stimulus (encode static indentation)
- **Rapidly adapting (RA)** -- transient firing at onset/offset only (encode dynamic indentation/changes)

**Four main mechanoreceptor types in glabrous (non-hairy) skin:**
- **Merkel cell-neurite complex (SA1-LTMR)**: sustained response, small RF, fine spatial detail/texture, encodes local skin curvature. All use **A-beta fibers**
- **Meissner's corpuscles (RA1-LTMR)**: transient response, small RF, flutter/light touch
- **Pacinian corpuscles (RA2-LTMR)**: transient response, large RF, high-frequency vibration (>100 Hz)
- **Ruffini endings (SA2-LTMR)**: sustained response, large RF, skin stretch (percept unclear -- "??")

**Hairy skin** has additional receptor types:
- Hair follicle LTMRs (circumferential endings around hair follicles -- zigzag, guard, awl/auchene types)
- **C-LTMRs**: unmyelinated fibers that sense gentle stroking -> **pleasurable touch**

Each receptor type forms a distinct **perceptual channel** -- activated by its specific stimulus type (the **adequate stimulus**), and spikes in each type generate the corresponding percept.

**Neural coding by primary afferents:**
- Each afferent has a **receptive field** defined by the location of its sensory endings in the skin
- SA1 afferent firing rate encodes **local curvature** (skin deformation) -- narrower probes create more intense local deformation and higher firing rates (Srinivasan & LaMotte 1991)
- Amount of indentation encoded by firing rate (Adrian 1925, Mountcastle 1966)
- Spatial pattern of active afferents encodes spatial location of touch stimuli
- SA1 afferents faithfully reproduce spatial patterns (e.g., Braille dots), while RA1 give blurrier representations

**Touch pathway to cortex -- two gross anatomical pathways:**

1. **Dorsal column-medial lemniscal pathway** (body surface touch):
   DRG neuron -> dorsal column -> dorsal column nuclei (medulla) -> **decussation** -> medial lemniscus -> **VPL nucleus of thalamus** -> S1 cortex (Areas 3b, 1, 2) -> S2 and higher areas

2. **Trigeminothalamic pathway** (face and head touch):
   Trigeminal nerve (CN V) -> trigeminal ganglion -> trigeminal sensory nuclei (principal sensory nucleus in **PONS**) -> **decussation in the PONS** (after trigeminal nuclei) -> trigeminothalamic tract -> **VPM nucleus of thalamus** -> S1 cortex face area
   - Key differences from DCML: nerve = CN V (not spinal), thalamic nucleus = **VPM** (not VPL), crosses at **pons** (not medulla)
   - **VPM = face, VPL = body** (exam: know which thalamic nucleus for which body region)

**Somatosensory cortex (S1):**
- Located in parietal lobe, **postcentral gyrus**
- Each hemisphere encodes touch from the **contralateral** side of the body
- S1 contains **Areas 3a, 3b, 1, and 2** -- hierarchical processing: Thalamus -> 3b -> 1 -> 2 -> higher areas
- Contains a **somatotopic map** (topographic map of body surface), species-appropriate
  - Primate: detailed finger/face maps
  - Rat: large whisker barrel representation
  - Star-nosed mole: each of 22 nose appendages mapped in S1
- Map is **distorted** -- most sensitive regions are magnified (cortical magnification)
- **Cortical columns** are the organizational unit (Mountcastle, 1960s): each column encodes one input type (RA or SA) from one skin location

**Somatotopic map is topographic because axonal projections maintain orderly neighbor-neighbor relationships** at every level of the pathway.

**Penfield's experiments (1940s-50s):** Electrical microstimulation of S1 in awake human patients evokes perception of touch localized to the corresponding body region. Recent work (Valle & Bensmaia, Science 2025) shows microstimulation of multiple S1 sites in patients with nerve injury can produce precise tactile percepts.

**Jenkins & Merzenich (1990):** S1 somatotopic maps show **plasticity** -- repeated tactile stimulation of specific fingers leads to expansion of their cortical representation.

**Higher-order processing (Touch 2 lecture):**

Sensory tuning gets **more complex** at each level:
- **Primary afferents**: simple excitatory receptive field on skin
- **Area 3b**: excitatory and **inhibitory subfields** (like center-surround in vision)
- **Area 2**: neurons tuned for **movement direction** across the skin, orientation of edges
- **S2 and beyond**: increasingly complex feature selectivity

**Active touch (haptics):** We actively move hands/fingers to explore objects, building up information over time using a combination of tactile, motor, and proprioceptive information. No neural tuning for specific whole objects has been found in somatosensory cortex (maybe in higher sensorimotor association areas).

**Neural coding question -- rate vs. timing (Romo experiments):**

The **flutter frequency discrimination task** (Ranulfo Romo, 2013): monkey compares two vibrotactile frequencies (f1 vs f2, separated by 500ms delay).
- S1 neurons show both **firing rate** and **precise interspike interval (periodicity)** information
- Interspike intervals encode frequency more accurately than mean firing rate
- BUT: using aperiodic stimuli (which abolish regular interspike intervals), monkeys can still perform the task
- **Microstimulation** of a single RA column in S1 can substitute for the mechanical f2 stimulus (Romo et al., 1998, 2000)
- **Key conclusion (professor emphasized):** Monkeys decode vibrotactile frequency from **mean firing rate, not precise interspike intervals**. The cortex throws away the more precise timing information! Firing rate codes are common in cortex; precise spike timing codes are rare.

**Sensory-to-decision transformation (de LaFuente & Romo, 2005):**
- In S1: spiking accurately encodes stimulus amplitude but does NOT predict detection, misses, or false alarms on single trials (pure sensory code)
- In **premotor cortex (PMC)**: neurons poorly encode stimulus amplitude but DO predict the animal's behavioral decision (hit vs miss, correct rejection vs false alarm)
- Gradual buildup of decision-related signals in premotor areas
- Area 3b responds ~20ms latency; premotor ~140-180ms latency
- Proportion of decision-predicting cells increases along hierarchy: 3b < 1 < 2 < S2 < premotor

## Key Facts / Equations
- SA = slowly adapting (sustained); RA = rapidly adapting (transient)
- LTMRs = low-threshold mechanoreceptors; HTMRs = high-threshold (pain)
- **Piezo2** = mechanically gated ion channel for touch transduction
- **TRPV1** detects temperature (hot); **TRPM8** detects cold
- Small RF = high spatial resolution (Merkel, Meissner in fingertips)
- Large RF = low spatial resolution but high sensitivity (Pacinian for vibration >100 Hz)
- SA cells encode static indentation; RA cells encode dynamic indentation
- **Glabrous skin** = hairless skin (e.g., palms); 3 main receptors: Merkel, Meissner, Pacinian
- **Ruffini endings** detect skin stretch
- **Free nerve endings** — present in skin (function not well defined in flashcards)
- **C-LTMR** = unmyelinated fibers for pleasurable touch (gentle stroking)
- **Adequate stimulus** = the specific stimulus that activates a receptor best
- Receptive field determined by location of sensory endings in the skin
- **Fingerprint ridges** cause vibration that drives RA1 transient response
- Body touch: dorsal column pathway -> VPL thalamus -> S1
- Face touch: trigeminothalamic pathway -> VPM thalamus -> S1
- **VPM = face (trigeminothalamic); VPL = body (DCML)** — know which thalamic nucleus for each
- **DCML pathway steps**: mechanoreceptors -> DRG (1st order) -> dorsal column -> medulla (synapse + cross) -> medial lemniscus -> VPL thalamus (2nd order synapse) -> S1 Area 3b (3rd order)
- **Trigeminothalamic pathway steps**: face receptors -> CN V -> trigeminal ganglion (1st order) -> trigeminal sensory nuclei in pons (2nd order) -> crosses at **PONS** -> VPM thalamus (3rd order) -> S1
- Body touch crosses midline at **medulla**; pain crosses in **spinal cord**
- S1 subareas hierarchy: Thalamus -> 3b -> 1 -> 2 -> higher areas
- **Area 3b** receives most thalamic input in S1
- S1 has somatotopic organization (Penfield's homunculus)
- **Cortical columns** = vertical groups processing same input from one skin location; can be RA or SA type
- **Star-nosed mole** has highest density of SA1-LTMRs ever recorded
- Somatotopic map forms because **axonal projections are topographic**
- Electrical stimulation of S1 evokes perception of touch (Penfield)
- Two-point discrimination threshold varies by body region (smallest on fingertips)
- **Inhibitory subfield** in Area 3b arises from inhibitory cells in dorsal column nucleus
- **Area 2**: elongated RFs, offset subfields, orientation and direction tuning
- **Active touch (haptics)**: determines location, shape, weight, texture
- **Neural coding types**: rate coding, phase coding, synchrony coding, time-to-first-spike coding
- **ISI (interspike interval)** = time between consecutive spikes; can encode frequency more precisely than rate
- **Romo flutter experiment**: S1 encodes frequency via both ISI and firing rate; monkeys decode using **mean firing rate, NOT ISI**
- Microstimulation of single RA column in S1 can substitute for real tactile stimulus (Romo 1998, 2000)
- **Sensory-to-decision transformation**: S1 = sensory code; premotor cortex = decision code
- Cortex uses firing rate code, not spike timing, for perceptual decisions (Romo)

## Connections
- [[pain_modulation]] -- distinct pathway from touch (anterolateral/spinothalamic vs dorsal column)
- [[basic_neuroanatomy]] -- S1 is in parietal lobe, postcentral gyrus
- [[center_surround_receptive_fields]] -- Area 3b has excitatory/inhibitory subfields analogous to visual center-surround
- [[cortical_plasticity]] -- somatotopic maps can reorganize (Jenkins & Merzenich 1990)
- [[decision_making]] -- Romo experiments show sensory-to-decision transformation from S1 to premotor cortex

## Exam Relevance
Lectures 12-13 (Touch 1 and 2). Key testable topics:
- Mechanoreceptor types, their adequate stimuli, and adaptation properties (SA vs RA, LTMR vs HTMR)
- **Piezo2** as the touch transduction channel
- Distinction between glabrous and hairy skin receptor types
- Dorsal column-medial lemniscal pathway (body) vs trigeminothalamic pathway (face)
- VPL (body) vs VPM (face) thalamic nuclei
- S1 subareas (3b -> 1 -> 2) and increasing complexity
- Cortical columns in S1 (Mountcastle)
- Somatotopic map and cortical magnification
- Romo flutter discrimination: rate code wins over timing code in cortex (professor strongly emphasized: "the cortex throws away information by using mean firing rate")
- Sensory-to-decision transformation: S1 encodes stimulus, premotor encodes decision
- Penfield microstimulation experiments

## Common Mistakes
- Confusing the touch pathway (dorsal column) with the pain pathway (anterolateral/spinothalamic) -- they are anatomically separate
- Assuming more precise neural coding (interspike intervals) is always the one used for perception -- the Romo experiments show cortex actually uses the less precise firing rate code
- Visceral pain/distension is interoception, NOT somatosensation (professor explicitly called this out)
- Ruffini endings detect skin stretch, but the percept is unclear (not well understood)
- S1 neurons encode raw sensory information; the behavioral decision emerges later in premotor areas -- don't conflate sensation with decision
