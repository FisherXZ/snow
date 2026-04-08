---
title: Innate Behaviors
course: neu
tags: [behavior, innate, hypothalamus, circuits, fruitless, exam-relevant]
sources: [03_16 Innate Behaviors.pdf, NEU100B_Midterm2_Study_v2.html]
confidence: medium
last_updated: 2026-04-07
---

## Definition
Innate (instinctive) behaviors are genetically hardwired behavioral programs that do not require learning, including aggression, mating, parenting, feeding, and defensive behaviors, often controlled by hypothalamic and brainstem circuits.

## Core Explanation
Innate behaviors are stereotyped, species-specific behavioral programs triggered by specific sensory stimuli (releasers). Key features:
- **Genetically specified**: present without learning or experience
- **Stereotyped**: performed in a fixed, species-typical pattern
- **Triggered by releasers**: specific sensory cues (pheromones, visual signals) activate the behavior

**Key circuits:**
- **Hypothalamic circuits** control many innate behaviors: ventromedial hypothalamus (VMH) for aggression and mating, lateral hypothalamus for feeding, medial preoptic area (MPOA) for parenting
- **Periaqueductal gray (PAG)** coordinates defensive behaviors (freezing, flight, fight)
- Optogenetic activation of specific hypothalamic neurons can trigger full behavioral programs (e.g., aggression, mating, parenting)

**Examples:**
- Male mouse aggression: VMH neurons activated by male pheromones
- Parenting: MPOA galanin+ neurons drive pup retrieval
- Predatory hunting: lateral hypothalamus and zona incerta circuits
- Defensive behaviors: medial hypothalamic defensive circuit

**Drosophila sex determination pathway (heavily tested):**

```
XX -> SXL -> TRA -> DSX_F + FRU_F  (female)
XY -> No SXL -> No TRA -> DSX_M + FRU_M  (male)
```

- **FruM** (Fruitless male-specific) is a **transcription factor** that constructs sex-specific neural circuits for courtship
- FruM regulates ~100-300 downstream genes -- it is a regulatory **switch**, not a single behavior gene
- When males **lack FruM**: no longer court females, sometimes court other males instead

**Complete Drosophila courtship circuit:**
Pheromone detection (DA1 glomerulus, cVA) -> touch (P1 interneurons) -> song (pIP10/vPR6) -> copulation

**Key FruM experiments:**
1. Females expressing FruM court other females
2. Activating all Fru neurons (TRPA1/heat) -> full courtship without female present
3. Song circuits **exist in females** but are silenced -- ChR2 activation produces song
4. P1 command neuron only in males

**cVA (pheromone) produces opposite behaviors in males vs females:**
- Both sexes' **DA1 projection neurons respond equally** to cVA -- the divergence is **downstream**
- **Females**: cVA -> DA1 PNs -> **aSP-g** -> ATTRACTION
- **Males**: cVA -> DA1 PNs -> **aSP-f** (FruM-expressing, **inhibitory**) -> SUPPRESSION of courtship
- Same sensory input -> different downstream routing -> opposite behavior
- The change is in **circuit wiring**, not receptor expression
- This is an example of circuit sufficiency vs necessity

**Peromyscus tunneling -- genetics of innate behavior:**
- **P. polionotus** = elaborate burrows with escape tunnels
- **P. maniculatus** = short burrows, no escape tunnels
- **Hybrids** = intermediate tunnel lengths
- Genetic mapping: only **3 QTL loci** account for tunnel **length**, 1 locus for escape tunnel **presence**
- Key insight: complex behavior controlled by few genes, but these genes work by building/modifying neural circuits -- the behavior itself isn't "simple" just because few genes vary between species

**VNO and pheromone-driven innate behaviors:**
- Pheromones are sensed by the **vomeronasal organ (VNO)** -- a separate system from the main olfactory pathway
- VNO drives innate behaviors: mating, fighting, fleeing
- Specialized for detecting species-specific chemical signals

## Key Facts / Equations
- VMH: aggression and mating circuits
- MPOA: parental behavior (galanin+ neurons)
- Lateral hypothalamus: feeding, predatory behavior
- PAG: defensive behaviors (freezing, flight, fight)
- Optogenetics can elicit full innate behavioral programs by activating specific hypothalamic populations
- Fixed action patterns: stereotyped motor sequences triggered by releasing stimuli
- **Sex determination**: XX->SXL->TRA->DSX_F+FRU_F / XY->no SXL->DSX_M+FRU_M
- **FruM** = transcription factor, regulatory switch for male courtship circuits
- **cVA routing**: DA1 PNs respond equally in both sexes; females -> aSP-g (attraction); males -> aSP-f (FruM+, inhibitory suppression)
- **Peromyscus**: P. polionotus elaborate burrows, hybrids intermediate, **3 QTL loci** for length
- **VNO** = separate pheromone system for innate behaviors

## Connections
- [[hypothalamus]] -- master controller of innate behaviors
- [[autonomic_nervous_system]] -- innate behaviors activate ANS responses
- [[motivation]] -- overlapping circuits with motivational drives
- [[olfaction]] -- pheromone detection triggers many innate behaviors; cortical amygdala mediates innate odor responses
- [[optogenetics]] -- key tool for demonstrating sufficiency of neural populations for specific behaviors

## Exam Relevance
Lecture 21 (Innate Behaviors). Key testable:
- Hypothalamic control of specific behaviors: VMH for aggression, MPOA for parenting
- Optogenetic evidence for sufficiency of specific neural populations
- **Sex determination pathway** (XX->SXL->TRA->DSX_F+FRU_F / XY->DSX_M+FRU_M) -- must be able to draw/recite
- **FruM**: what it does, what happens when absent, key experiments (practice midterm)
- **cVA opposite behaviors**: same DA1 PNs, different downstream routing (aSP-g vs aSP-f)
- **Peromyscus tunneling**: species differences, hybrid result, QTL mapping (3 loci for length)
- Song circuits exist in females but silenced (ChR2 can activate them)

## Common Mistakes
- FruM is a **developmental wiring** factor, not a signal-strength factor -- without FruM, the circuit junction was never built, not that sensitivity is reduced
- cVA produces opposite behaviors NOT because of different receptor expression, but because of different **downstream circuit routing** (aSP-g vs aSP-f)
- Song circuits **exist** in female flies but are silenced -- they are not absent
- P1 command neuron is only in males
- Peromyscus behavior is controlled by few genes (3 QTL), but the genes build complex circuits
