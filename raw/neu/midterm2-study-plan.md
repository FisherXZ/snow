# MCB161 Midterm 2 Study Plan

> **For LLM-assisted learning:** Each block ends with copy-paste prompts. Paste them directly into Claude/GPT and ask follow-ups until the concept clicks. Don't move on until you can answer the checkpoint questions cold.

**Goal:** Cover 4-5 weeks of unreviewed lecture content in 2 days using high-yield review + active LLM dialogue

**Approach:** Practice exam topics first (highest ROI), LLM for active recall + concept explanation, timed practice exam on Day 2 afternoon

**Materials available:**
- `/Downloads/Midterm 2 Review.pptx.pdf` — review session slides (144 pages, use as reference)
- `/Downloads/Midterm___Practice_Questions_export/Practice Midterm Questions BLANK 2026.pdf` — do this timed on Day 2
- `/Downloads/Midterm___Practice_Questions_export/Practice Midterm KEY 2026.pdf` — check answers

**Lecture slides** (skim only if confused after LLM explanation — organized by exam relevance):
- `/Downloads/Lecture_slides_export 2/02_23 Touch 1.pdf` — mechanoreceptor types, transduction, receptive fields
- `/Downloads/Lecture_slides_export 2/02_25 Touch 2.pdf` — Romo lab, S1 hierarchy, rate vs ISI coding
- `/Downloads/Lecture_slides_export 2/02_27 Pain and Pain Modulation.pdf` — anterolateral system, PAG, opioids
- `/Downloads/Lecture_slides_export 2/03_13 Wang Merzenich Discussion Slides.pdf` — Hebbian plasticity, multi-digit RFs
- `/Downloads/Lecture_slides_export 2/03_02 Hearing 1 Identification.pdf` — cochlea, tonotopy, hair cells
- `/Downloads/Lecture_slides_export 2/03_04 Hearing 2 Sound Localization.pdf` — ITD, ILD, MSO, delay lines
- `/Downloads/Lecture_slides_export 2/03_06 Hearing 3 Bat Echolocation.pdf` — echo delay, FM-FM neurons, acoustic fovea
- `/Downloads/Lecture_slides_export 2/03_09 Olfaction 1.pdf` — ORs, glomeruli, combinatorial code
- `/Downloads/Lecture_slides_export 2/03_11 Olfaction 2.pdf` — piriform cortex, cortical amygdala, sparse code
- `/Downloads/Lecture_slides_export 2/03_16 Innate Behaviors.pdf` — FruM circuit, Peromyscus tunneling, Tinbergen
- `/Downloads/Lecture_slides_export 2/03_18 Hippocampus Space.pdf` — place cells, trisynaptic circuit, grid/border/HD cells
- `/Downloads/Lecture_slides_export 2/03_20 rhythms and oscillations.pdf` — LFP, EEG/MEG/ECoG, theta-gamma coupling
- `/Downloads/Lecture_slides_export 2/04_03 motor control.pdf` — M1, motor homunculus, LPC vs MPC (lower priority)
- `/Downloads/Lecture_slides_export 2/03_18 Video Recording Hippocampus and Space.mp4` — supplemental video
- `/Downloads/Lecture_slides_export 2/Lecture2_methods_DYT.pdf` — methods (covered in midterm 1, reference only)
- `/Downloads/Lecture_slides_export 2/Lecture3_autonomic_DYT.pdf` — autonomic (reference only)
- `/Downloads/Lecture_slides_export 2/lecture4_retina.pdf` — retina (midterm 1 material, skip)
- `/Downloads/Lecture_slides_export 2/01_20 Intro Neural Circuits Systems Behavior 2026.pdf` — intro (skip)
- `/Downloads/Lecture_slides_export 2/04_10 movement disorders.pdf` — after exam date, skip
- `/Downloads/Lecture_slides_export 2/04_13 motivation.pdf` — after exam date, skip
- `/Downloads/Lecture_slides_export 2/04_15 reinforcement learning.pdf` — after exam date, skip
- `/Downloads/Lecture_slides_export 2/04_17 drugs and addiction.pdf` — after exam date, skip
- `/Downloads/Lecture_slides_export 2/04_20 emotion.pdf` — after exam date, skip
- `/Downloads/Lecture_slides_export 2/04_22 attention and working memory.pdf` — after exam date, skip
- `/Downloads/Lecture_slides_export 2/04_27 executive control.pdf` — after exam date, skip

---

## Day 1 — April 6

---

### Block 1: Touch, Pain, Cortical Map Plasticity
**Time:** ~3.5 hours | **Practice exam questions:** 6 (most of any day)

**What to know:**

**Touch:**
- 4 mechanoreceptor types — SA1 (Merkel, small RF, indentation), SA2 (Ruffini, stretch), RA1 (Meissner, flutter ~20Hz), RA2/Pacinian (vibration >100Hz, large RF)
- SA = fires continuously through stimulus; RA = fires only at onset/offset
- Touch pathway: DRG → dorsal column (ipsilateral) → decussates at **medulla** → VPL thalamus → S1
- S1 somatotopic map: cortical magnification (fingertips/lips > body area proportional)

**Romo Lab (exam question verbatim asks about this):**
- Task: monkey discriminates flutter frequency f1 (20Hz) vs f2 (varies)
- ISI (interspike interval) encodes frequency MORE accurately than firing rate
- BUT monkey uses **mean firing rate** — proved by: aperiodic stimuli destroy ISI, performance unchanged
- Also: S1 microstimulation replaces real touch stimulus — monkey can't tell difference
- **The punchline: cortex throws away ISI info and reads rate**

**Pain:**
- Crosses at **spinal cord** (not medulla — this is explicitly on the practice exam)
- Pathway: C-fibers/Aδ → dorsal horn → anterolateral system → thalamus → S1 (localization) + ACC/insula (emotion)
- ACC lesion = pain without suffering ("it hurts but I don't care")
- PAG (midbrain) → raphe/locus ceruleus → dorsal horn → enkephalin interneurons → μ-OR → suppresses pain
- Morphine mimics enkephalin at μ-OR. Naloxone blocks it.

**Wang & Merzenich 1995 (3 practice questions on this alone):**
- Manipulation: synchronously stimulate distal portions of digits 2+3+4 (normally digits are touched one at a time)
- Result: S1 neurons develop **multi-digit receptive fields** spanning the trained digits
- Where did plasticity occur? **S1 cortex** — VPL thalamus showed 0% multi-digit RFs
- Mechanism: Hebbian LTP — correlated inputs summate → depolarize post-synaptic cell → NMDA unblocked → LTP at correlated synapses
- Why normal map is sharp: digits normally stimulated asynchronously → inputs uncorrelated → separate representations maintained

- [ ] **Step 1: Read Romo + Wang/Merzenich sections in review slides (use as map, not deep read)**

- [ ] **Step 2: LLM dialogue — paste these prompts one at a time**

```
Prompt A: "Explain the Romo flutter frequency experiment. Why does the brain use mean
firing rate instead of ISI even though ISI is more informative? What does the
microstimulation result prove?"

Prompt B: "Walk me through the Wang & Merzenich 1995 experiment. What was the
manipulation, what happened to S1 receptive fields, where did the plasticity occur,
and how does Hebbian LTP explain it?"

Prompt C: "What is the difference between how touch and pain cross the midline?
What are the clinical implications of this difference?"
```

- [ ] **Step 3: Checkpoint — answer these without looking**

```
1. TRUE/FALSE: Rapidly adapting mechanoreceptors fire throughout a sustained indentation.
   (Answer: FALSE — they fire only at onset/offset)

2. Where does pain cross the midline? Where does touch cross?
   (Pain: spinal cord. Touch: medulla)

3. Romo replaced f2 with electrical stimulation of one S1 column. The monkey performed
   equally well. What two things does this prove?
   (S1 is causally sufficient for perception; brain reads firing rate not ISI)

4. After Wang/Merzenich training, you record from VPL thalamus. What do you find?
   (All single-digit RFs — 0% multi-digit. Plasticity is cortical only.)

5. How does the PAG suppress pain? Name the full chain.
   (PAG → raphe/LC → dorsal horn → enkephalin interneurons → μ-OR on nociceptors/projection neurons)
```

- [ ] **Step 4: Milestone — do practice exam Touch + Pain questions (pp. 1 of blank exam)**

---

### Block 2: Auditory System + Bat Echolocation
**Time:** ~3 hours | **Practice exam questions:** 2

**What to know:**

**Cochlea/Hearing:**
- Base = stiff = high frequency; Apex = floppy = low frequency → **tonotopic map**
- Tonotopy preserved from cochlea → auditory nerve → inferior colliculus → A1 cortex
- **Earliest tonotopic map: cochlear basilar membrane itself**
- Inner hair cells (IHCs) = transduction; Outer hair cells (OHCs) = amplification

**Sound Localization:**
- ITD (interaural time difference): low frequencies; computed in **MSO** (mammals) / nucleus laminaris (birds)
  - Mechanism: **delay lines** (variable axon lengths) + **coincidence detection** (neuron fires when both ears' inputs arrive simultaneously)
  - ITD → azimuth (left-right position)
- ILD (interaural level difference): high frequencies; computed in **LSO**
  - ILD → used for high freq because head blocks short wavelengths

**Bat Echolocation:**
- Range = (speed of sound × echo delay) / 2 → 1 meter = 6 ms delay
- Distance: echo delay → FM-FM area in cortex (delay-tuned neurons)
- Velocity: Doppler shift → CF-CF area
- Acoustic fovea: overrepresentation of echo frequency on basilar membrane + in cortex
- Simmons phantom echo: bats trained to real platforms, tested with electronic echoes → 60 μsec = 1 cm resolution
- Call phases: search (long/slow) → approach → buzz (fast/short, final strike)

- [ ] **Step 1: LLM dialogue**

```
Prompt A: "What is a tonotopic map, what is the earliest stage of the auditory system
that has one, and how is it created by cochlear mechanics?"

Prompt B: "Explain how the brain computes ITD. What is the mechanism (delay lines +
coincidence detection), which nucleus does this in mammals vs. birds, and what spatial
property does ITD encode?"

Prompt C: "How do bats use echo delay to compute target distance? What is the Simmons
phantom echo experiment and what does it prove? What are FM-FM neurons?"
```

- [ ] **Step 2: Checkpoint**

```
1. What is a tonotopic map? What is the EARLIEST stage of the auditory system with one?
   (Map of frequency across space. Cochlea/basilar membrane.)

2. ITD is used for [low/high] frequencies. ILD is used for [low/high] frequencies.
   (ITD: low. ILD: high.)

3. A bat emits an 80 kHz call. The echo returns at 83 kHz. What does this mean and what
   does the bat do about it?
   (Target approaching → Doppler shift. Bat lowers call frequency to keep echo at
   preferred 61 kHz / acoustic fovea frequency.)

4. What is a coincidence detector and where are they in the auditory localization pathway?
   (Neuron that fires only when inputs from both ears arrive simultaneously.
   MSO in mammals, nucleus laminaris in birds.)
```

- [ ] **Step 3: Milestone — do practice exam Auditory questions**

---

## Day 2 — April 7

---

### Block 3: Olfaction + Innate Behaviors (FruM)
**Time:** ~3 hours | **Practice exam questions:** 3

**What to know:**

**Olfaction:**
- **Mouse: ~1,000 OR genes; Human: ~400** (practice exam fill-in-the-blank)
- One neuron → one OR (one receptor per neuron rule)
- All ORNs with same OR → converge on same **glomerulus** (~1,000 glomeruli)
- Each odorant activates multiple glomeruli = **combinatorial code**
- Glomerulus → mitral cells → two targets:
  - **Piriform cortex**: diffuse/non-topographic projections → sparse code → **odor learning and recognition**
  - **Cortical amygdala**: clustered projections (~2 zones) → **innate aversion/attraction**
- Root & Axel 2014: inhibiting amygdala terminals abolished innate aversion (TMT/fox urine) AND attraction (2PE). Activating TMT-tagged neurons with light = aversion. Activating 2PE-tagged neurons = attraction.

**Drosophila Courtship / FruM (1 practice question, needs precision):**
- Sex determination cascade: XX → SXL → TRA → **FruM** (male) or FruF (female)
- FruM = male-specific transcription factor (~100-300 downstream genes)
- FruM absent → males don't court females; court other males instead
- FruM sufficient: females expressing FruM court other females
- cVA pheromone: both sexes detect it at DA1 glomerulus equally, but FruM rewires downstream circuit → male suppresses courtship (vs. female attraction)

**Peromyscus (for context, likely short answer):**
- Complex tunneling behavior controlled by just 3 QTL genes for tunnel length + 1 gene for escape tunnel presence

- [ ] **Step 1: LLM dialogue**

```
Prompt A: "Explain the combinatorial code in olfaction. How do ~400 receptors encode
10,000+ odors? What is a glomerulus and what is the convergence rule?"

Prompt B: "Compare the projections from mitral cells to piriform cortex vs. cortical
amygdala. How do they differ topographically, and how does this relate to their
functions (learned vs. innate odor behaviors)?"

Prompt C: "What is the fruitless gene (FruM)? What happens to male courtship when FruM
is absent? What does it mean that the same pheromone (cVA) is detected identically
in males and females but drives opposite behaviors?"
```

- [ ] **Step 2: Checkpoint**

```
1. Fill in: All ORNs expressing the same OR project to a single ____ in the olfactory bulb.
   (glomerulus)

2. Humans have ~____ functional OR genes; mice have ~____.
   (400; 1,000)

3. Mitral cell projections to piriform cortex are [topographic/diffuse]. To cortical
   amygdala they are [topographic/diffuse]. What is the functional consequence?
   (Piriform: diffuse → learning/recognition. Amygdala: topographic clusters → innate behavior.)

4. What changes when FruM is absent in male Drosophila?
   (Males don't court females; increased male-male courtship)
```

- [ ] **Step 3: Milestone — do practice exam Olfaction + Drosophila questions**

---

### Block 4: Hippocampus + Rhythms & Oscillations
**Time:** ~3 hours | **Practice exam questions:** 4

**What to know:**

**Hippocampus:**
- **Trisynaptic circuit** (practice exam asks you to draw this):
  `Entorhinal Cortex (EC) → Dentate Gyrus (DG) → CA3 → CA1 → back to EC`
- All hippocampal input/output flows through **entorhinal cortex**
- Place cells: CA1/CA3 pyramidal neurons fire when animal is at a specific location
- Place fields are NOT topographically organized in hippocampus (randomly scattered)
- Entorhinal cortex cell types (matching question on practice exam):
  - **Grid cells**: fire at multiple locations in hexagonal lattice; encode metric distance
  - **Border cells**: fire near walls/boundaries of environment
  - **Head direction cells**: fire when animal faces a specific direction, regardless of location
  - **Entorhinal cortex (as a region)**: main input/output gateway of hippocampus

**Rhythms & Oscillations:**
- Measurement types (matching question on practice exam):
  - **EEG**: scalp electrodes, non-invasive, skull = low-pass filter, ~10 cm² resolution
  - **MEG**: SQUIDs, non-invasive, higher spatial resolution (2–3 mm), requires magnetically shielded room
  - **ECoG**: electrodes directly on cortex surface, invasive, only used in neurosurgery patients
- **LFP (local field potential)**: extracellular potential reflecting collective synaptic/dendritic activity of nearby neurons
- Frequency bands: delta (0.5–4), theta (4–8), alpha (8–12), beta (12–30), gamma (30–100 Hz)
- **Theta-gamma coupling (Lisman)**: gamma cycles nested within theta; hypothesis = limits working memory to ~7 items
- **Wallis lab**: closed-loop theta disruption → impairs learning → theta is **causal**, not just correlational
- **Binding hypothesis (Singer)**: neurons encoding same object synchronize at gamma. Critiques: no readout mechanism, spatial reference frames may solve binding without synchrony.
- **Three sources of oscillations**: (1) pacemaker cells (STG ganglion, medial septum), (2) recurrent circuits, (3) entrainment to rhythmic behavior
- SCN (suprachiasmatic nucleus) = master circadian clock; lesion → circadian rhythm abolished; receives retinal input for light entrainment

- [ ] **Step 1: LLM dialogue**

```
Prompt A: "Draw and explain the trisynaptic circuit of the hippocampus. What are the
four regions and which direction does information flow? What is the role of entorhinal
cortex?"

Prompt B: "What are grid cells, border cells, and head direction cells? Where are they
found, and what does each encode?"

Prompt C: "Explain the difference between EEG, MEG, and ECoG — what does each measure,
what are the trade-offs, and which is most invasive?"

Prompt D: "What is the binding hypothesis? What does it claim oscillations do, and what
are the main critiques?"
```

- [ ] **Step 2: Checkpoint**

```
1. Draw the trisynaptic circuit. Label EC, DG, CA3, CA1 with arrows.
   (EC → DG → CA3 → CA1 → back to EC)

2. Match: Grid cell / Border cell / Head direction cell
   A. Fires at boundaries of environment
   B. Fires at hexagonal lattice of locations; encodes metric distance
   C. Fires when animal faces a specific direction regardless of location
   (A=Border, B=Grid, C=Head direction)

3. Match: EEG / MEG / ECoG
   A. Measures potentials non-invasively; skull = low-pass filter
   B. Uses SQUIDs; requires magnetically shielded room
   C. Electrodes on cortex surface; only in neurosurgery patients
   (A=EEG, B=MEG, C=ECoG)

4. Wallis lab disrupted theta in OFC with closed-loop microstimulation.
   What happened, and what does it prove?
   (Learning was impaired. Theta oscillations are causally required for learning,
   not just correlated with it.)
```

- [ ] **Step 3: Milestone — do practice exam Hippocampus + Rhythms questions**

---

### Block 5: Full Timed Practice Exam + Weak Area Review
**Time:** ~2.5 hours

- [ ] **Step 1: Do the full blank practice exam under timed conditions (no notes)**
  - File: `Practice Midterm Questions BLANK 2026.pdf`

- [ ] **Step 2: Score against key**
  - File: `Practice Midterm KEY 2026.pdf`

- [ ] **Step 3: For each wrong answer, paste to LLM**

```
Prompt template: "I got this question wrong: [paste question]. I answered [your answer].
The correct answer is [key answer]. Explain why I was wrong and what I need to understand."
```

- [ ] **Step 4: Re-read any review slide sections for topics you missed**

- [ ] **Step 5: Do one final LLM sweep of weak areas**

---

## Critical Numbers (memorize these)

| Fact | Number |
|---|---|
| Human OR genes | ~400 |
| Mouse OR genes | ~1,000 |
| Bat echo distance resolution | 60 μsec = 1 cm |
| 1 meter range = echo delay | 6 ms |
| Peromyscus tunneling QTL genes | 3 (length) + 1 (escape tunnel) |
| Theta frequency | 4–8 Hz |
| Gamma frequency | 30–100 Hz |
| Human ITD range | 0–500 μsec |
| Working memory items (Lisman) | ~7 |

## Key Papers (one-line each)

| Paper | Claim |
|---|---|
| Romo lab | Cortex reads mean firing rate from S1, not ISI; S1 microstimulation replaces real touch |
| Wang & Merzenich 1995 | Synchronous tactile training → multi-digit RFs in S1 via Hebbian LTP; plasticity at cortex not thalamus |
| Root & Axel 2014 | Cortical amygdala required for innate odor valence; specific neurons encode aversion/attraction |
| Simmons bat phantom echo | Bats use echo delay for distance; 60 μsec = 1 cm resolution |
| Wallis lab | Theta disruption impairs learning → oscillations are causal |
| O'Keefe 1971 | Place cells in hippocampus (Nobel 2014) |
| Moser & Moser | Grid cells in entorhinal cortex (Nobel 2014) |
| Demir & Dickson 2005 | FruM is master controller of Drosophila courtship — necessary and sufficient |
