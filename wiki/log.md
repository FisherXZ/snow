# Session Log

Append-only record of all sessions. Format: `## [YYYY-MM-DD] <type> | <description>`
Grep-friendly: `grep "^## \[" wiki/log.md | tail -10` shows last 10 entries.

---

## [2026-04-06] init | Wiki initialized, raw/ structure scaffolded
Sources available in raw/neu/: 22 files (lecture PDFs, diagrams, practice exam, study plan)
Sources available in raw/cs189/: 4 files (hw1, images)
Wiki pages: 0 | Gaps logged: 0

## [2026-04-06] ingest | MCB161_Practice_Exam.md
Pages created: 0 | Pages updated: 0
Key concepts: exam questions identified covering intro circuits, methods, autonomic NS, retina, LGN/V1, wiring, color/motion/depth, object recognition, decision making
Exam-relevant topics flagged: all — this is the practice exam itself

## [2026-04-06] ingest | MCB161_Practice_Exam_KEY.md
Pages created: 24 | Pages updated: 0
Key concepts: white/gray matter, stretch reflex, crayfish escape circuit, model organisms, genetic expression systems, electrophysiology, optogenetics, DREADDs, TRAP technique, autonomic nervous system, baroreflex, hypothalamus, NST, retina, phototransduction, Weber's law, fovea, center-surround receptive fields, color vision, direction selectivity, LGN, V1, chemoaffinity hypothesis, critical period, Hebbian learning, dorsal/ventral streams, color constancy, motion perception, binocular disparity, object recognition, face patches, decision making
Exam-relevant topics flagged: all concepts tagged exam-relevant based on practice exam coverage

## [2026-04-06] ingest | 01_20 Intro Neural Circuits Systems Behavior 2026.pdf
Pages created: 1 (basic_neuroanatomy) | Pages updated: 3 (white_and_gray_matter, stretch_reflex, crayfish_escape_circuit)
Key concepts: basic neuroanatomy, CNS/PNS, brain divisions, cortical lobes, Brodmann areas, sensory systems overview, visual pathway hierarchy (~20 areas), crayfish circuit details (sufficiency/necessity of LGI)
Exam-relevant topics flagged: crayfish circuit sufficiency/necessity experiments

## [2026-04-06] ingest | Lecture2_methods_DYT.pdf
Pages created: 0 | Pages updated: 6 (electrophysiology, optogenetics, dreadds, trap_technique, genetic_expression_systems, model_organisms)
Key concepts: enriched methods pages with lecture source references
Exam-relevant topics flagged: all methods topics already flagged from practice exam

## [2026-04-06] ingest | Lecture3_autonomic_DYT.pdf
Pages created: 0 | Pages updated: 4 (autonomic_nervous_system, baroreflex, hypothalamus, nucleus_of_the_solitary_tract)
Key concepts: enriched ANS pages with interoceptive hierarchy, autonomic regulation layers
Exam-relevant topics flagged: all ANS topics already flagged from practice exam

## [2026-04-06] ingest | Lectures 4-10 (Vision, Wiring, Development)
Pages created: 0 | Pages updated: 14 (retina, phototransduction, webers_law, fovea, center_surround_receptive_fields, color_vision, direction_selectivity_retina, lgn, v1, chemoaffinity_hypothesis, critical_period, hebbian_learning, dorsal_ventral_streams, color_constancy)
Key concepts: source references added from lecture PDFs; content already comprehensive from practice exam extraction
Exam-relevant topics flagged: all vision/wiring topics already flagged

## [2026-04-06] ingest | Lectures 11-21 (Touch, Pain, Hearing, Olfaction, Plasticity, Innate Behaviors)
Pages created: 6 (touch_somatosensory, pain_modulation, hearing_auditory, olfaction, cortical_plasticity, innate_behaviors)
Key concepts: mechanoreceptor types, dorsal column pathway, gate control theory, cochlear tonotopy, ITD/ILD, one-receptor-one-neuron rule, somatotopic map reorganization, VMH/MPOA/PAG circuits
Exam-relevant topics flagged: mechanoreceptor adaptation, gate control, tonotopy, olfactory coding

## [2026-04-06] ingest | Lectures 22-26 (Hippocampus, Oscillations, Motor, Movement Disorders, Motivation)
Pages created: 5 (hippocampus, oscillations, motor_control, movement_disorders, motivation)
Key concepts: place cells, grid cells, cognitive map, H.M., phase precession, communication through coherence, motor hierarchy, population vector, direct/indirect BG pathways, Parkinson's/Huntington's, AgRP/POMC, wanting vs liking
Exam-relevant topics flagged: place/grid cells, BG pathways, dopamine in motivation

## [2026-04-06] ingest | Lectures 27-32 (RL, Drugs, Emotion, Attention/WM, Executive Control)
Pages created: 5 (reinforcement_learning, drugs_addiction, emotion, attention_working_memory, executive_control)
Key concepts: RPE and Schultz experiment, TD learning, drug mechanisms (cocaine/amphetamine/opioids), ventral-dorsal striatum shift, amygdala fear conditioning, extinction as new learning, biased competition, persistent activity, PFC subregions
Exam-relevant topics flagged: RPE concept, drug mechanisms, fear conditioning paradigm, PFC functions

## [2026-04-06] ingest | 14955.full.pdf (Conway et al. 2010)
Pages created: 1 (color_science_review) | Pages updated: 0
Key concepts: cone-opponent retinal ganglion cell types, double-opponent cells in V1, color processing hierarchy (V1->V2->V4/PIT->IT), gene therapy for color blindness in squirrel monkeys, microstimulation of IT biases color judgments, micromap model of color architecture in V1 blobs
Exam-relevant topics flagged: reinforces color vision, V1, LGN, color constancy lecture material

## [2026-04-07] teach | Piezo2 + Romo + Touch/Pain Pathways + Plasticity
Topics covered: Piezo2 structure (homotrimeric, propeller blades, microsecond opening), SA1 vs RA1 structural context for adaptation, Romo aperiodic dissociation (rate vs ISI), microstimulation result, touch pathway (dorsal column → crosses at medulla → VPL → S1), pain pathway (anterolateral → crosses immediately in spinal cord → VPL + ACC/insula), TRPV1, Brown-Séquard, PAG descending modulation, gate control theory, Merzenich cortical plasticity (synchrony → merged maps, use → expanded maps)
Pages updated: wiki/neu/touch_somatosensory.md (confidence low→medium, added Piezo2 structural detail)
Pages created: none
Gaps logged: 3 (Piezo2 mechanism, Romo logic, pathway crossing levels)

## [2026-04-07] quiz | Block 1 — Touch, Pain, Plasticity
Questions: 7 inference-level | Strong: pathway anatomy, PAG circuit, Romo rate coding, decision transformation
Gaps found: sensory-to-decision transformation, gate control inhibitory interneuron direction, Pacinian high-pass filter, central sensitization terminology
Worked problems filed: wiki/neu/worked-problems/block1-quiz-2026-04-07.md

## [2026-04-07] quiz | Block 2 — Auditory System
Questions: 6 inference-level | Gaps found: OHC amplification direction, barn owl IC/elevation, bat harmonic phase comparison
Worked problems filed: wiki/neu/worked-problems/block2-quiz-2026-04-07.md

## [2026-04-07] quiz | Block 3 — Olfaction & Innate Behaviors
Questions: 5 inference-level | Gaps: piriform weak-distributed adjectives, piriform vs amygdala memory storage, FruM developmental wiring vs signal strength, OB experiment design
Worked problems filed: wiki/neu/worked-problems/block3-quiz-2026-04-07.md

## [2026-04-07] ingest | NEU100B_Midterm2_Study_v2.html
Source: friend's study guide (flashcard format, 65 cards across 14 subtopics)
Pages created: 0 | Pages updated: 7 (touch_somatosensory, pain_modulation, hearing_auditory, olfaction, innate_behaviors, hippocampus, oscillations)
Key concepts added: trigeminothalamic pathway (CN V -> pons crossing -> VPM), VPM=face/VPL=body, hyperalgesia peripheral mechanism (bradykinin sensitizes TRPV1 threshold), Choi et al 2011 (ChR2 random piriform + shock/reward), dense vs sparse coding definitions, glutamate antagonist station test (blocks innate at epithelium/OB/amygdala, NOT piriform), VNO pheromone system, cVA opposite-behavior routing (aSP-g attraction vs aSP-f FruM+ suppression), sex determination pathway (XX->SXL->TRA->DSX_F+FRU_F), Peromyscus tunneling (3 QTL loci), acoustic fovea clarification (NOT area of space), FM-FM (echo delay->distance) and CF-CF (Doppler->velocity) explicit definitions, STRF definition (auditory equivalent of visual RF), path integration (self-motion, place fields stable in dark), three oscillation sources (pacemaker cells, recurrent circuits, entrainment), SCN (master circadian clock, retinal input, lesion->no rhythm), population activity vectors (length=rate, angle=identity, distance=discriminability), auditory nerve triple encoding (place code, rate, phase locking), MS demyelination application (right NM demyelinated -> owl perceives straight-ahead as LEFT), LFP definition, EEG/MEG/ECoG distinctions, Wallis lab causal theta experiment
Index updated: yes (hearing_auditory, olfaction, innate_behaviors, hippocampus, oscillations descriptions expanded)


## [2026-04-08] save | Wang et al. 1995 — Cortical Plasticity Timing
Type: paper explanation + synthesis
Filed to: wiki/neu/cortical_plasticity.md (full rewrite), wiki/neu/hebbian_learning.md (LTP/LTD mechanism added)
Source: Wang X, Merzenich MM, Sameshima K, Jenkins WM. "Remodelling of hand representation in adult cortex determined by timing of tactile stimulation." Nature 378, 71–75 (1995).
Key knowledge added: two-bar behavioral training paradigm; synchrony→LTP→mRF integration; asynchrony→LTD→segregation; mRF properties (equal latency/strength per component digit); dorsal band as negative-space artifact; VPL thalamus control proving cortical origin; Ca²⁺ amplitude rule for LTP vs LTD (CaMKII vs PP1/calcineurin); NMDA coincidence window ~20 ms
