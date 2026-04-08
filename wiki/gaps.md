# Gaps & Learning Journal

Narrative entries — rich enough that reading them later reconstructs exactly what was
confusing, what mistake was made, what the correct understanding is, and whether it closed.

Format for each entry:

### [DATE] Concept name — course
**What I struggled with:** specific confusion, not just the concept name
**The mistake I made:** the wrong belief written out explicitly
**Correct understanding:** explanation good enough to not re-derive
**Context:** how it surfaced (quiz, practice exam, /explain session)
**Status:** active | Times surfaced: N | Last seen: DATE
**Related:** [[page1]], [[page2]]

For resolved entries, add:

**How it clicked:** what finally made it land
**Resolved on:** DATE | Got it right N sessions in a row

---

## Active Gaps

### [2026-04-07] FruM circuit — developmental wiring vs signal strength — neu
**What I struggled with:** Said antenna neuron "can't receive" pheromone without FruM — missed that it's a developmental wiring failure
**The mistake I made:** Framed it as a signal-strength problem (not enough pheromone) rather than a connectivity problem
**Correct understanding:** Without FruM, the antenna neuron was never wired into the courtship circuit during development — axon guidance failed to form the correct downstream connection. No amount of pheromone fixes this. High concentration doesn't help because the downstream circuit junction literally doesn't exist — it was never built. FruM specifies connectivity during development, not sensitivity during signaling.
**Context:** /quiz session 2026-04-07, Block 3 Q3b
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[innate_behaviors]]

### [2026-04-07] Piriform vs amygdala memory storage — neu
**What I struggled with:** Said learned fear is stored in piriform — wrong
**The mistake I made:** Conflated odor identity (piriform) with fear association (amygdala)
**Correct understanding:** Piriform = odor identity decoder (recognizes "this glomerular pattern = Stimulus B"). Amygdala = fear association storage (CS-US link: Stimulus B → shock). Piriform lesion → can't decode odor identity → amygdala never gets "this is Stimulus B" signal → no fear behavior. But fear memory is intact in amygdala — recoverable by direct stimulation. Two separate stores.
**Context:** /quiz session 2026-04-07, Block 3 Q2c
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[olfactory_system]]

### [2026-04-07] OB ablation optogenetics experiment design — neu
**What I struggled with:** Proposed optogenetics experiment was correct direction but imprecise — didn't specify stimulating amygdala neurons directly
**The mistake I made:** Said "activate olfactory cells and compare" — too vague; need to specify bypassing the pathway entirely
**Correct understanding:** To test if fear memory is intact vs signal blocked: directly stimulate amygdala neurons that previously encoded the fear (bypassing ORNs, OB, and piriform entirely). If mouse freezes → memory intact in amygdala, problem is signal transmission. If no freeze → memory was also disrupted.
**Context:** /quiz session 2026-04-07, Block 3 Q2b
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[olfactory_system]]

### [2026-04-07] Piriform encoding adjectives — neu
**What I struggled with:** Said piriform has "no response" to naive odorants — missed that it has a weak distributed response before learning
**The mistake I made:** Treated "unlearned" as "silent" — it's active but unstructured
**Correct understanding:**
- BEFORE learning: piriform shows **weak, distributed** response — glomerular input arrives, synaptic weights uniformly low, many neurons fire weakly
- AFTER learning: piriform shows **sparse, strong, consistent** response — LTP has potentiated specific glomerulus→piriform synapses, few neurons fire strongly and reliably
- Opposites to remember: weak↔strong, distributed↔sparse, unstructured↔consistent
- Mechanism: Hebbian LTP (coincident odorant + aversive signal → NMDA → Ca²⁺ → LTP at those specific synapses)
**Context:** /quiz session 2026-04-07, Block 3 Q1a/c
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[olfactory_system]]

### [2026-04-07] Memory consolidation — hippocampus as temporary index — neu
**Result:** missing-specificity
**What I struggled with:** Knew old memories stored elsewhere, couldn't explain the consolidation mechanism
**The mistake I made:** Said "DG to CA3 lost?" — too narrow; entire trisynaptic circuit is needed for new encoding, and the reason old memories survive is consolidation to neocortex, not just "stored differently"
**Correct understanding:** Hippocampus = temporary index for new episodic memories. Over weeks/months, repeated reactivation (replay during sleep) gradually transfers representations to neocortex (semantic memory). Old memories fully consolidated → independent of hippocampus. New episodic memories need the full trisynaptic circuit (DG separation + CA3 binding + CA1 mismatch + theta compression) for initial encoding. Destroy hippocampus → can't file new episodes, but old ones already in cortical storage survive. H.M. = factory destroyed, warehouse intact.
**Context:** /quiz session 2026-04-07, Block 4 Q6b
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[hippocampus_space]]

### [2026-04-07] Phase precession reading — predict next theta sequence — neu
**Result:** blank
**What I struggled with:** Could identify current position from theta sequence but couldn't predict next cycle's sequence or explain what decoding enables
**The mistake I made:** Didn't connect "sequence shifts forward by one each cycle" to the broader function
**Correct understanding:** Each theta cycle contains past→present→future compressed sequence. Next cycle: entire sequence shifts forward by one position (D-E-F after C-D-E). This = theta sequence decoding / neural trajectory prediction. Useful beyond navigation: same mechanism supports mental simulation — hippocampus plays forward possible future trajectories without moving. Enables route planning, decision-making at choice points (replay both options, reward system evaluates), and imagination.
**Context:** /quiz session 2026-04-07, Block 4 Q5b+c — blank on both
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[hippocampus_space]]

### [2026-04-07] Theta compression → NMDA → sequence learning — neu
**Result:** blank
**What I struggled with:** Knew theta was needed for learning, couldn't explain WHY — the specific mechanism linking theta to LTP
**The mistake I made:** Couldn't articulate: place fields exist without theta, but sequence binding requires temporal compression
**Correct understanding:** Place fields form via EC→CA1 direct input (no theta needed). But sequence learning requires theta because: (1) phase precession compresses seconds-long trajectory into 125 ms theta cycle (2) now sequential place cells fire within ~20 ms of each other (3) this is inside the NMDA coincidence window (4) → Hebbian LTP → synapses between sequential place cells strengthen → "A leads to B leads to C" is learned. Without theta: place cells fire seconds apart → outside NMDA window → no sequence binding → rat knows where it is but not how to get to the goal. Medial septum → hippocampus (cholinergic + GABAergic) drives theta as pacemaker.
**Context:** /quiz session 2026-04-07, Block 4 Q3b
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[hippocampus_space]]

### [2026-04-07] CA3 pattern completion — recurrent connections as mechanism — neu
**Result:** missing-specificity
**What I struggled with:** Knew CA3 fires the maze pattern from partial cue, couldn't name the specific property enabling it
**The mistake I made:** Said "association? Hebbian? LTP?" — right ingredients but didn't connect them to recurrent connections
**Correct understanding:** CA3 has recurrent connections (~4% connectivity between CA3 neurons). During learning, co-active neurons strengthen recurrent synapses via Hebbian LTP. Later, partial cue activates a few CA3 neurons → recurrent connections reactivate the full stored pattern (autoassociative recall). This is pattern completion. Also: EC projects directly to CA1 (bypassing CA3) so CA1 can form new place fields without CA3, but cannot do partial-cue reconstruction.
**Context:** /quiz session 2026-04-07, Block 4 Q2a
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[hippocampus_space]]

### [2026-04-07] Piezo2 structural mechanism — neu
**What I struggled with:** Not yet tested — covered in teaching session, not yet quizzed
**The mistake I made:** N/A — pre-emptive log
**Correct understanding:** Piezo2 is homotrimeric with propeller-blade TM segments; opens in microseconds when membrane deforms; same channel in SA1 and RA1 but surrounding structure (stiff Merkel disk vs elastic Meissner lamellae) determines adaptation rate
**Context:** /explain session 2026-04-07, Block 1 deep dive
**Status:** active | Times surfaced: 0 | Last seen: 2026-04-07
**Related:** [[touch_somatosensory]]

### [2026-04-07] Romo aperiodic dissociation logic — neu
**What I struggled with:** Not yet tested — covered in teaching session, not yet quizzed
**The mistake I made:** N/A — pre-emptive log
**Correct understanding:** Aperiodic stimuli preserve mean firing rate but destroy ISI; equal discrimination performance → cortex reads rate not ISI; microstimulation of S1 alone sufficient for frequency percept
**Context:** /explain session 2026-04-07, Block 1 deep dive
**Status:** active | Times surfaced: 0 | Last seen: 2026-04-07
**Related:** [[touch_somatosensory]]

### [2026-04-07] Sensory-to-decision transformation (de LaFuente & Romo) — neu
**What I struggled with:** Did not recognize the finding during quiz — knew rate coding result but not the S1 vs premotor decision coding distinction
**The mistake I made:** Conflated S1 encoding the stimulus with S1 encoding the decision
**Correct understanding:** S1 (area 3b) encodes stimulus amplitude faithfully every trial regardless of monkey's report — pure sensory code. Premotor cortex encodes the forming decision — predicts report before monkey responds. Gradient: 3b→1→2→S2→premotor goes from pure sensory to pure decision. Lesion premotor = perception intact, report broken.
**Context:** /quiz session 2026-04-07, Block 1 Q2 — blank on first attempt, correct after re-explain
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[touch_somatosensory]], [[decision_making]]

### [2026-04-07] OHC amplification direction — neu
**What I struggled with:** Predicted IHC fire more without OHC — got the direction backwards
**The mistake I made:** Thought OHC suppress/filter the signal; actually they ADD mechanical energy via prestin
**Correct understanding:** OHC electromotility (prestin) pushes basilar membrane on each cycle → amplifies motion by ~40 dB at tuned frequency → IHC see larger deflection → fire more. Remove OHC → less basilar membrane motion → IHC fire less. ~40 dB sensitivity loss.
**Context:** /quiz session 2026-04-07, Block 2 Q1b
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[hearing_auditory]]

### [2026-04-07] Residual low-freq localization with MSO lesion — neu
**What I struggled with:** Couldn't identify what allows rough left/right judgment when left MSO is gone
**The mistake I made:** Assumed complete loss of low-freq localization
**Correct understanding:** (1) ILD exists at low freq — very small (~0) since head barely casts shadow, but nonzero and processed via intact LSO. (2) Right MSO is intact and still processes left-side sounds. Combination gives coarse lateralization but not precise azimuth.
**Context:** /quiz session 2026-04-07, Block 2 Q2c
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[hearing_auditory]]

### [2026-04-07] Barn owl IC = first 2D spatial map — neu
**What I struggled with:** Didn't know what IC uniquely computes vs NL; didn't know elevation mechanism
**The mistake I made:** Didn't distinguish NL (ITD only, 1D) from IC (ITD+ILD combined, 2D)
**Correct understanding:** NL = coincidence detectors for ITD (azimuth only, 1D). IC = first place ITD and ILD converge → neurons tuned to specific 2D locations in space. Lesion IC → can hear, can detect ITDs and ILDs separately, but cannot combine them → lose ability to aim. Elevation = ILD via asymmetric ear placement (one ear higher) + feather ruff as parabolic dish.
**Context:** /quiz session 2026-04-07, Block 2 Q3 — explained, not attempted
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[hearing_auditory]]

### [2026-04-07] Bat harmonic phase comparison mechanism — neu
**What I struggled with:** Didn't understand how harmonics achieve µs resolution — knew the answer existed but not the mechanism
**The mistake I made:** Couldn't explain why comparing across harmonics gives better resolution than a single harmonic
**Correct understanding:** Each harmonic has a different period. High harmonics (e.g., 4f₀ at 100 kHz, period=10 µs) show a large phase shift per µs of delay — detectable. Same 1 µs shift on f₀ (period=40 µs) is a tiny fraction — undetectable alone. Brain compares phase shifts across multiple harmonics simultaneously = Vernier caliper using multiple scales → µs resolution from neurons that individually can only resolve ~ms. Remove harmonics → only f₀ → resolution collapses to ~100 µs.
**Context:** /quiz session 2026-04-07, Block 2 Q4b
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[hearing_auditory]]

### [2026-04-07] Pacinian high-pass filter mechanism — neu
**What I struggled with:** Couldn't explain why Pacinian responds at 250 Hz and Merkel doesn't, given both use Piezo2
**The mistake I made:** Described SA/RA difference in terms of adaptation labels, not structural mechanism
**Correct understanding:** Pacinian lamellar capsule = high-pass mechanical filter. Elastic lamellae absorb slow/sustained deformation but transmit rapid vibration cycles directly to inner core → Piezo2 opens each cycle. Merkel's stiff disk can't mechanically follow 250 Hz oscillation → deformation never reaches Piezo2 at that frequency. Same channel, capsule structure determines what frequencies reach it.
**Context:** /quiz session 2026-04-07, Block 1 Q7 — blank
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[touch_somatosensory]]

### [2026-04-07] Central sensitization terminology — neu
**What I struggled with:** Got direction right (expansion = harmful, persistent pain) but couldn't name the phenomenon
**The mistake I made:** Missing term: central sensitization. Also didn't distinguish nociceptive barrage (C fiber) vs use-driven (Aβ) as different drivers of same Hebbian mechanism
**Correct understanding:** Sustained C fiber firing (e.g., capsaicin) → Hebbian LTP in pain pathway → expanded nociceptive cortical territory → lowered thresholds → allodynia + hyperalgesia without ongoing injury. This is central sensitization. Different from Merzenich training (Aβ-driven, fine touch) — same Hebbian rule, different input pathway.
**Context:** /quiz session 2026-04-07, Block 1 Q5 — directionally correct, missing terminology
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[pain_modulation]], [[touch_somatosensory]]

### [2026-04-07] Gate control inhibitory interneuron — neu
**What I struggled with:** Described Aβ as activating an excitatory interneuron instead of inhibitory; couldn't connect gate failure to allodynia mechanism
**The mistake I made:** Inverted the gate: Aβ activates INHIBITORY interneuron (closes gate). In chronic pain/allodynia, that inhibitory interneuron loses function → gate stays open → light touch activates pain transmission neuron
**Correct understanding:** Normal gate: Aβ → inhibitory interneuron → blocks pain transmission neuron. Allodynia: inhibitory interneurons undergo apoptosis/silencing → Aβ input arrives normally but gate hardware is broken → light touch = pain. Enkephalin treatment bypasses the broken gate by acting presynaptically on C fiber terminals directly.
**Context:** /quiz session 2026-04-07, Block 1 Q3
**Status:** active | Times surfaced: 1 | Last seen: 2026-04-07
**Related:** [[pain_modulation]], [[touch_somatosensory]]

### [2026-04-07] Touch vs pain pathway crossing level — neu
**What I struggled with:** Not yet tested — covered in teaching session, not yet quizzed
**The mistake I made:** N/A — pre-emptive log
**Correct understanding:** Touch (dorsal column) crosses at medulla; pain (anterolateral/spinothalamic) crosses immediately in spinal cord. Brown-Séquard: right cord lesion = ipsilateral touch loss + contralateral pain loss below lesion
**Context:** /explain session 2026-04-07, Block 1 deep dive
**Status:** active | Times surfaced: 0 | Last seen: 2026-04-07
**Related:** [[touch_somatosensory]], [[pain_modulation]]

---

## Resolved Gaps

*(none yet)*
