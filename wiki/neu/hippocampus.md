---
title: Hippocampus and Spatial Navigation
course: neu
tags: [hippocampus, memory, spatial, place-cells, exam-relevant]
sources: [03_18 Hippocampus Space.pdf, NEU100B_Midterm2_Study_v2.html]
confidence: medium
last_updated: 2026-04-07
---

## Definition
The hippocampus is a medial temporal lobe structure essential for spatial navigation and episodic memory, containing place cells that fire at specific locations and forming a cognitive map of the environment.

## Core Explanation
The hippocampus sits at the **top of multiple sensory hierarchies** -- receives highly processed, multimodal input via entorhinal cortex.

**Two main functions:**
1. **Learning about objects/events** (episodic memory)
2. **Spatial representations** (cognitive map)

**Trisynaptic circuit (must be able to draw on exam):**
EC (layer 2/3) -> **Dentate Gyrus (DG)** -> **CA3** -> **CA1** -> EC (deep layers) -> high-level cortex
- Also: direct EC 2/3 -> CA1 input exists (but not required for correct exam answer)
- **Entorhinal cortex** = main INPUT/OUTPUT GATEWAY of the hippocampus

**Place cells (O'Keefe, 1971):**
- Pyramidal neurons in hippocampal CA1 and CA3 that fire when an animal is at a specific location in the environment (the cell's "place field")
- Different cells have different place fields, collectively **tiling the entire environment**
- Place fields remap when the animal enters a new environment
- **NOT a topographic map** -- cells with different place fields are **randomly mixed** in hippocampus
- Population activity creates a **unique pattern** for each location
- Neural decoders accurately predict position from population activity
- Place fields are **multimodal** -- anchored to visual cues but also **stable in the dark**; blind rats form them via touch
- Nobel Prize to O'Keefe (2014) for discovery of place cells

**Grid cells (Moser & Moser):**
- Neurons in the entorhinal cortex (medial EC) that fire at regular hexagonal grid of locations
- Each grid cell has a specific spacing and orientation
- Grid cells provide a metric coordinate system for navigation
- Grid cells are thought to implement **path integration**
- Nobel Prize to Moser & Moser (2014) shared with O'Keefe

**Head direction cells:** Fire when the animal faces a specific direction, regardless of location

**Border/boundary cells:** Fire when the animal is near an environmental boundary

**Entorhinal cortex division:**
- **MEC** encodes: grid cells, border cells, head direction cells
- **LEC** encodes: object location relative to animal

**Path integration:**
- Tracking position by **summing self-motion signals** over time (vestibular + proprioceptive)
- Evidence: place fields remain **stable in the dark**; blind rats form place fields via touch; grid cells fire normally in dark once environment is familiar
- Grid cells are thought to implement path integration: each firing field = specific displacement, regular spacing = metric ruler for distance

**Cognitive map theory:** The hippocampus constructs an internal representation (map) of the spatial environment, enabling flexible navigation, shortcuts, and detours.

**Memory functions:**
- Hippocampus is critical for forming new declarative/episodic memories
- **Patient H.M.**: bilateral medial temporal lobectomy -> profound anterograde amnesia (could not form new memories but retained old ones); couldn't form spatial maps of new environments
- Hippocampal damage impairs spatial navigation and memory formation

## Key Facts / Equations
- Place cells: fire at specific locations (CA1, CA3); tile environment; NOT topographic
- Grid cells: hexagonal firing pattern (entorhinal cortex); metric coordinate system
- Head direction cells: fire for specific facing direction
- Border cells: fire near boundaries
- **MEC**: grid, border, head direction cells; **LEC**: object location
- H.M.: hippocampal lesion -> anterograde amnesia
- O'Keefe & Moser Nobel Prize 2014
- Place fields remap across environments
- **Path integration**: position tracking via self-motion signals; place fields stable in dark
- **Trisynaptic circuit**: EC -> DG -> CA3 -> CA1 -> EC (must draw with labels)
- Entorhinal cortex = main input/output gateway of hippocampus

## Connections
- [[olfaction]] -- olfactory input reaches hippocampus via entorhinal cortex
- [[hebbian_learning]] -- long-term potentiation (LTP) in hippocampus is the model for Hebbian learning
- [[oscillations]] -- theta rhythm is prominent in hippocampus during navigation; phase precession compresses trajectories for sequence learning
- [[basic_neuroanatomy]] -- medial temporal lobe

## Exam Relevance
Lecture 22 (Hippocampus and Space). Key testable:
- Place cells and their properties (tile environment, remap, multimodal, stable in dark)
- Grid cells, head direction cells, border cells -- definitions and locations
- **Trisynaptic circuit** (EC -> DG -> CA3 -> CA1 -> EC) -- must draw with labels and direction
- Cognitive map theory
- H.M. and amnesia (anterograde, spared old memories)
- **Path integration**: definition, evidence (dark, blind rats, grid cells)
- MEC vs LEC encoding
- Place fields are NOT topographic -- randomly mixed in hippocampus

## Common Mistakes
- Place cells are NOT topographically organized -- neighboring place fields do NOT correspond to neighboring neurons in hippocampus (this is different from somatotopy or retinotopy)
- Path integration works without vision (place fields stable in dark) -- it uses vestibular and proprioceptive signals
- H.M. could not form NEW memories but retained OLD ones -- the hippocampus is for encoding, not permanent storage
- Grid cells are in entorhinal cortex, NOT in hippocampus proper
- Direct EC -> CA1 input means CA1 can form place fields without CA3, but cannot do partial-cue reconstruction (pattern completion requires CA3 recurrent connections)
