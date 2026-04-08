---
title: Olfaction (Smell)
course: neu
tags: [olfaction, chemosensory, olfactory-bulb, exam-relevant]
sources: [03_09 Olfaction 1.pdf, 03_11 Olfaction 2.pdf, NEU100B_Midterm2_Study_v2.html]
confidence: medium
last_updated: 2026-04-07
---

## Definition
Olfaction detects airborne chemicals via olfactory receptor neurons (ORNs) in the nasal epithelium, each expressing one odorant receptor gene; signals converge onto glomeruli in the olfactory bulb before reaching piriform cortex.

## Core Explanation
**Peripheral olfactory processing:**
1. ~1000 odorant receptor genes in mice (~400 in humans), each ORN expresses only ONE receptor type (one-receptor-one-neuron rule)
2. Odorant molecules bind to G-protein-coupled receptors on ORN cilia, activating adenylyl cyclase -> cAMP -> cyclic nucleotide-gated channels open -> depolarization
3. All ORNs expressing the same receptor converge onto the same **glomerulus** in the olfactory bulb (convergence rule)
4. ~2 glomeruli per receptor type (one per half-bulb)

**CRITICAL: ORs are GPCRs, NOT ligand-gated ion channels** (actual midterm Q2A: "ORs are ligand-gated ion channels" = FALSE)

**Olfactory bulb processing:**
- **Mitral cells** and **tufted cells** are the output neurons of glomeruli
- Periglomerular cells and granule cells provide lateral inhibition (sharpen odor representations)

**Central olfactory pathway:**
Olfactory bulb -> piriform cortex (primary olfactory cortex) -> orbitofrontal cortex, amygdala, entorhinal cortex
- Unlike other senses, olfaction does NOT relay through the thalamus before reaching cortex (though thalamus is involved later)
- Strong connection to amygdala (emotional associations) and hippocampus via entorhinal cortex (odor memories)

**Combinatorial coding:**
- Each odorant activates a unique combination of receptor types
- Each receptor responds to multiple odorants
- The identity of an odor is encoded by the pattern of active glomeruli (combinatorial code)

**Population activity vectors for odor discrimination:**
- Each odor activates a specific combination of glomeruli -> forms a **population activity vector**
- In the vector: **length** represents firing rate/activity level; **angle/direction** represents identity of active neurons
- Two odors are easier to discriminate when vectors are farther apart (**Euclidean distance** or cosine angle)
- Fly evidence: discrimination behavior correlates with vector distance

**Cortical amygdala vs piriform cortex (key distinction for exam):**

**Cortical amygdala:**
- Mitral cells form **dense clusters** of terminals on specific **subregions**
- Two major zones: attraction vs aversion
- Channeled organization mediates **innate** attraction/aversion to odors

**Piriform cortex:**
- Mitral cells make many **random branches** throughout the entire piriform
- Projections are **diffuse and highly overlapping**
- Each odor activates a **sparse, randomly distributed** set of piriform neurons
- Piriform **learns** to associate these patterns with odor identity and behavior

Individual mitral cells project to BOTH targets -- each receives similar info, but wiring pattern differs completely.

**Dense vs sparse coding:**
- **Dense code**: large fraction of neurons active (e.g., projection neurons/mitral cells in OB)
- **Sparse code**: very small fraction of neurons active (e.g., Kenyon cells in Drosophila / piriform cortex neurons)
- Advantages of sparse coding: efficient representation, can detect many ORN combinations, easy to learn associations, sparser = easier to read out different patterns for different stimuli
- FALSE exam trap: "Dense-to-sparse transformation occurs in BOTH amygdala and piriform" -- only piriform uses sparse code; amygdala uses zone-based organization

**Choi et al. 2011 -- proof that piriform uses learning (actual midterm Q2C, 12 pts):**
1. Express **ChR2** in a **random subset** of piriform neurons
2. Activate those cells via light stimulation
3. Pair light activation with either **foot shock** or **water reward** during training
- Result: foot shock training -> light activation -> mouse **flees** (aversion); reward training -> light activation -> mouse **licks/approaches** (attraction)
- Conclusion: an **arbitrary** set of piriform neurons can be associated with either aversion or attraction through learning. Piriform doesn't have hardwired odor meaning -- it learns associations.

**Glutamate antagonist at each olfactory station (actual midterm Q2B, 4 pts):**
- **Blocks innate behavior** at: (a) olfactory epithelium, (b) olfactory bulb, (d) cortical amygdala
- Does **NOT block** at: (c) piriform cortex -- piriform handles **learned**, not innate behavior
- Glutamate is the main excitatory neurotransmitter at synapses throughout the olfactory pathway; blocking upstream of amygdala blocks innate behavior

**VNO (vomeronasal organ) and pheromones:**
- Separate system from the main olfactory pathway
- VNO drives **innate behaviors**: mating, fighting, fleeing
- Specialized for detecting species-specific chemical signals (pheromones)

## Key Facts / Equations
- ~1000 receptor genes in mice, ~400 in humans
- One receptor per neuron, one glomerulus per receptor type
- Combinatorial code: odor identity = pattern of activated receptors
- **ORs are GPCRs** -- NOT ligand-gated ion channels (actual midterm trap)
- Pathway: ORNs -> olfactory bulb (glomeruli) -> piriform cortex (bypasses thalamus initially)
- Strong links to emotion (amygdala) and memory (hippocampus)
- Nobel Prize to Buck and Axel (2004) for odorant receptor discovery
- **Population activity vectors**: length = rate, angle = identity, discriminability = Euclidean distance
- **Cortical amygdala** = dense, clustered, zone-based -> innate behavior
- **Piriform** = sparse, random, learned associations
- **Choi et al. 2011**: ChR2 in random piriform neurons + shock or reward -> same neurons, opposite behaviors -> piriform is learned
- **Glutamate antagonist**: blocks innate at epithelium, OB, cortical amygdala; NOT piriform
- **VNO** = separate pheromone-sensing system for innate behaviors

## Connections
- [[hearing_auditory]] -- both are sensory systems with specialized transduction
- [[hippocampus]] -- olfactory input reaches hippocampus via entorhinal cortex
- [[innate_behaviors]] -- pheromone-driven behaviors use vomeronasal organ; cortical amygdala mediates innate odor responses
- [[emotion]] -- amygdala processes innate odor valence (attraction/aversion zones)

## Exam Relevance
Lectures 18-19 (Olfaction 1-2). Key testable:
- One-receptor-one-neuron rule, glomerular convergence, combinatorial coding
- **ORs are GPCRs, NOT ligand-gated ion channels** (actual midterm Q2A)
- Olfactory pathway (no thalamic relay), connections to emotion and memory
- **Cortical amygdala (innate, dense/clustered) vs piriform cortex (learned, sparse/random)** -- this distinction is heavily tested
- **Choi et al. 2011** experiment: method, pairing, result (actual midterm Q2C, 12 points)
- **Glutamate antagonist** at each station: which blocks innate behavior? (actual midterm Q2B, 4 points)
- Dense vs sparse coding definitions and advantages
- Population activity vectors for odor discrimination
- VNO and pheromones as separate innate behavior system

## Common Mistakes
- ORs are **GPCRs**, NOT ligand-gated ion channels (tested on actual midterm -- students lost points)
- Piriform cortex handles **learned** odor associations, NOT innate -- cortical amygdala handles innate
- Dense-to-sparse transformation occurs in piriform, NOT in amygdala (amygdala uses zone-based organization)
- Glutamate antagonist at piriform does NOT block innate olfactory behavior -- it only blocks learned behavior
- Before learning, piriform shows weak distributed response (not silent) -- after learning, sparse strong consistent response
