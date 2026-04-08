---
title: Hearing and Auditory System
course: neu
tags: [auditory, hearing, cochlea, tonotopy, speech, exam-relevant]
sources: [03_02 Hearing 1 Identification.pdf, 03_04 Hearing 2 Sound Localization.pdf, 03_06 Hearing 3 Bat Echolocation.pdf, NEU100B_Midterm2_Study_v2.html]
confidence: medium
last_updated: 2026-04-07
---

## Definition
The auditory system converts sound pressure waves into neural signals via hair cells in the cochlea, then processes frequency (tonotopy), sound identity, and spatial location through a hierarchy of brainstem nuclei and cortical areas.

## Core Explanation

**Three functions of the auditory system (from lecture):**
1. **Reflexes** (e.g., acoustic startle)
2. **Identification** -- recognizing what a sound is (Hearing 1 focus)
3. **Localization** -- determining where a sound comes from (Hearing 2 focus)

**Elementary features of sound:** frequency, loudness, timing. Identification is based on recognizing **spectrotemporal patterns** (shown via spectrograms of spoken words HAT, HIT, HEAD).

**Peripheral processing -- the cochlea:**

1. Sound waves enter the ear canal, vibrate the **tympanic membrane** (eardrum)
2. **Ossicles** (malleus, incus, stapes) amplify and transmit vibrations to the **oval window**
3. Vibrations create **traveling waves** along the **basilar membrane** in the cochlea
4. Cochlea anatomy (cross-section): three fluid-filled chambers -- **scala vestibuli**, **scala media**, **scala tympani** -- with the **Organ of Corti** sitting on the basilar membrane in the scala media
5. **Basilar membrane** is **3.3 cm** long; connected to the middle ear at the base and to the **helicotrema** at the apex
6. **Frequency decomposition**: the cochlea separates complex sounds into component frequencies (like a Fourier transform). Natural sounds are sums of component frequencies; the basilar membrane mechanically decomposes them
7. **Tonotopic organization**: base = **high frequency (20 kHz)**, apex = **low frequency (200 Hz)**
   - Base: basilar membrane is **narrow and stiff** -> resonates at high frequencies
   - Apex: basilar membrane is **wide and floppy** -> resonates at low frequencies
   - Each frequency creates a **standing wave of vibration** that peaks at a specific location along the membrane
   - Examples from lecture: 100 Hz vibration peaks near apex, 1000 Hz in middle, 10,000 Hz near base; mixed frequencies create multiple peaks

**Hair cell transduction (Organ of Corti):**
- **Inner hair cells** are the primary sensory receptors (transduce vibrations into neural signals)
- **Outer hair cells** amplify vibrations (not detailed in this lecture)
- Stereocilia bundles on inner hair cells sit beneath the **tectorial membrane**
- Sound-induced vibrations cause **shearing motion** between basilar and tectorial membranes -> deflects stereocilia
- **Tip links** connect adjacent stereocilia; deflection stretches tip links -> opens **mechanically gated K+ channels** -> **K+ influx** -> depolarization
- Depolarization drives **glutamate release** at synapse with **auditory nerve fibers** (spiral ganglion neurons)
- Louder sounds = larger stereocilia deflection = larger Vm oscillation = higher spike rate in auditory nerve fibers
- Softer sounds = smaller deflection = lower spike rate

**Frequency tuning curves:**
- Each hair cell / auditory nerve fiber has a **characteristic frequency** (CF) -- the frequency requiring the lowest threshold to elicit a response
- **Frequency tuning curves** (Reichenbach & Hudspeth 2010): V-shaped plots showing threshold (dB) vs frequency for individual fibers
- Across the population of auditory nerve fibers, CFs tile the full frequency range -> **tonotopic map** in the auditory nerve

**Auditory nerve encoding of three features:**
1. **Frequency** (pitch): encoded by **which fibers are active** within the tonotopic map -- **place code**
2. **Loudness**: encoded by **firing rate** of the active fibers
3. **Timing**: encoded by **precise timing of spikes** relative to sound pressure peaks -- **phase locking** (spikes occur at consistent phases of the sound wave)

**Central auditory pathway:**
Cochlea -> **auditory nerve** -> **cochlear nuclei** (dorsal + ventral; initial processing) -> **superior olivary nuclei** (sound localization, reflexes) -> **lateral lemniscus** -> **inferior colliculus** (IC) -> **medial geniculate nucleus** (MGN, thalamus) -> **primary auditory cortex (A1)** -> **belt areas** (higher-order)

- **Tonotopy is preserved** at every level of the pathway (Zhang 2002): cochlea, cochlear nuclei, LSO, MSO, MNTB, IC, MGN, A1 all show tonotopic maps
- A1 has a **tonotopic map** (1-5-15-20 kHz gradient shown in lecture)
- **Belt areas** surround A1 and process more complex features

**Hierarchical processing for sound identification (4 levels from lecture):**
1. **Cochlea/auditory nerve**: transduction, frequency decomposition
2. **Cochlear nuclei**: fast encoding of single frequencies
3. **A1 cortex**: local elements across frequency and time (pitch, FM sweeps)
4. **Belt areas**: tuning for more complex spectrotemporal patterns (calls, natural sounds)

**Spectrotemporal receptive fields (STRFs):**
- STRFs are the **auditory equivalent of a visual receptive field** -- they describe how an auditory neuron responds to combinations of frequencies over time, capturing the neuron's preferred spectrotemporal feature
- Measured using random tones or ripple noise stimuli (Escabi 2003)
- **Inferior colliculus STRFs**: simple -- brief frequency impulses (e.g., brief 3 kHz pulse)
- **A1 cortex STRFs**: more complex -- tuned for frequency transitions (e.g., 1->4 kHz transition) or **FM sweeps** (frequency-modulated sweeps across time) (Theunissen 2012)
- STRFs have **excitatory and inhibitory subfields** (analogous to center-surround in vision)
- Key concept: **neurons act as filters** that recognize specific auditory features

**Belt areas -- complex feature tuning:**
- Belt areas and higher auditory areas contain neurons with complex feature tuning
- In monkeys: neurons discriminate different **communication calls** (coo, grunt, girney) and are also tuned for **spatial position** (azimuth) of sound source (Romanski, Rauschecker)
- Single cortical neuron example: responds strongly to "bark" call at specific azimuth but weakly to other calls

**Songbird forebrain -- tuning for song features (Allison Doupe, UCSF):**
- In songbirds, neurons in high-level auditory areas (HVC, LMAN, Area X, RA, DLM circuit) spike to specific syllable combinations within the **bird's own song**
- Responses are selective: strong response to bird's own song, weak to reversed song or conspecific songs
- Neurons require specific **syllable sequences** (e.g., respond to "abcdef" but not to "abcd" or "ef" alone) -- combination selectivity

**Human speech processing -- STG phoneme encoding:**
- In humans, the **superior temporal gyrus (STG)** encodes phonetic elements like consonants and vowels, but **not whole words** (Chan, Cash, Cereb Ctx 2014)
- STG neurons respond to pure tones, phonemes, and other natural sounds with different selectivity profiles
- **Single-neuron recording in human STG** (Leonard, Gwilliams, Chang, Nature 2024): individual neurons encode complex acoustic-phonetic features -- tuned for specific phoneme categories (e.g., one neuron responds to words containing /ae/ vowel like "face", "apple")

**Speech processing hierarchy (from linguistics, mapped to brain regions):**
- Sound waveform -> **ear** (air to neural)
- Spectrotemporal / frequency decomposition -> **inferior colliculus**
- Local spectrotemporal features (pitch, FM sweeps) -> **A1 cortex**
- Phonemes -> **STG** (belt areas)
- Syllables, words, sentences, meaning -> **elsewhere in STG** (Wernicke's area) or other cortical regions

**Language processing in the brain (Geschwind 1979):**
- **Broca's area**: speech production
- **Wernicke's area**: speech comprehension
- **Wernicke's aphasia**: patients cannot understand speech but can produce words fluently (fluent but meaningless speech)

**McGurk effect:**
- Speech perception depends on **vision** as well as audition
- High-level speech processing integrates visual input (lip movements) with auditory input
- Demonstrates that speech perception is multisensory, not purely auditory

**Sound localization (Hearing 2 -- detailed):**

Sound localization = determining direction of sound source from passive listening using subtle acoustic cues embedded in the stimulus.

**Three binaural/monaural cues:**
1. **Interaural Time Difference (ITD)**: microsecond difference in arrival time between ears; varies with azimuth (R-L position); ITD = 0 to ~500 usec in humans; used for **low frequency sounds**
2. **Interaural Level Difference (ILD)**: loudness difference between ears due to head shadow; ILD = 0 to ~20 dB; used for **high frequency sounds**
3. **Monaural spectral (frequency) cues**: vary with elevation and front-back position

**Strategy**: sound interacts with head/ears -> creates specific timing and loudness in each ear -> auditory transduction encodes these -> CNS compares across ears to compute ITD and ILD -> infer sound location

**Barn owl sound localization (M. Konishi):**
- Barn owls catch prey in total darkness with **2 degree** localization accuracy
- Owls have asymmetric ears: **ITD encodes azimuth**, **ILD encodes elevation**
- Combination of ITD + ILD specifies a **unique location** in space
- ITD increases by **2 microseconds per degree** away from midline

**Owl ITD pathway -- nucleus laminaris circuit:**
- Ear -> auditory nerve -> **Nucleus Magnocellularis (NM)**: monaural cells that phase-lock to sound pressure peaks (each spike encodes timing in ipsilateral ear)
- NM -> **Nucleus Laminaris (NL)**: first site to receive BOTH left and right ear input
- NL neurons are **coincidence detectors** operating on <100 usec timescale
- NM axons vary in length, acting as **delay lines** -- systematic differences in axon length create a **topographic map of ITD** in NL
- This ITD map is NOT inherited from the cochlea -- it is a product of ITD computation via circuit architecture
- NL neurons have **auditory spatial receptive fields** (tuned to specific ITDs, e.g., 45 usec R ear leading; Carr & Konishi 1990; Funabiki & Konishi 2011)

**MS demyelination application (tested on actual midterm Q3D):**
- If MS reduces myelination in the **right NM** only, and sound comes from straight ahead (0 ITD):
- Right NM signals arrive **late** at NL due to slower conduction
- This mimics the pattern of a sound source on the **LEFT** (where left ear normally leads)
- Owl perceives straight-ahead sound as coming from the **LEFT**
- Key reasoning: demyelination = slower conduction = delayed signal = perceived as if that ear is farther from the source

**Map of auditory space in inferior colliculus (IC):**
- ITD map from NL is combined with ILD map to create neurons with 2D **auditory spatial receptive fields** in the IC external nucleus (ICX)
- These form an orderly **map of auditory space** around the animal
- System measures ITD at **10 usec resolution**

**ITD calculation in mammals:**
- Computed in the **medial superior olive (MSO)** -- analogous to NL in birds
- MSO receives excitatory, glutamatergic input from **bushy cells** in cochlear nuclei from both ears
- Same principles: **coincidence detectors** + **delay lines**

**ILD calculation:**
- Computed in the **lateral superior olive (LSO)** -- uses level differences for high-frequency sound localization

**Bat echolocation (Hearing 3 -- detailed):**

**Active sound localization**: emitting energy (sound) that echoes off targets, analyzing echoes to determine distance and direction. Used by bats, dolphins/whales, oilbirds, cave swiftlets, shrews, catfish.

**Discovery**: 1790s -- bats navigating in darkness was mysterious; 1938 -- **Donald Griffin** recorded ultrasound calls from bats.

**Griffin's grid of wires experiment**: 1-mm wires, 1 foot apart, ~9 inch wing span. Normal flight: bats rarely hit wires. Ears plugged or lips taped: hit rate increased to chance level. Proves echolocation requires both emission and reception of sound.

**Two types of echolocation calls:**
1. **FM bats** (e.g., Eptesicus fuscus): frequency-modulated sweeps (broadband, short pulses ~20-40 ms)
2. **CF-FM bats** (e.g., Pteronotus parnelli, mustache bat): constant frequency component + FM sweep; multiple harmonics (1st ~30 kHz, 2nd ~61 kHz, 3rd ~90 kHz)

**Echo features encode target properties:**
- **Echo delay** -> target **distance** (Range = c x t / 2; c = 330 m/sec; 1 meter = 6 ms pulse-echo delay)
- **Doppler shift** -> target **relative velocity** (f = (1 - v_s,r/c) * f_0)
- **Amplitude** -> subtended angle (related to target size)
- **Flutter in returning frequency** -> wingbeat frequency of insects (prey identification)

**Call structure during prey approach** (Stidsholt, J. Exp. Biol. 2025):
- **Search phase**: long, powerful calls sampling large sensory volumes (few meters range)
- **Approach phase**: faster calling with lower intensity, narrower sensory volumes
- **Buzz phase**: very fast calls sampling small sensory volumes (1-2 feet range), high redundancy
- Pulse-echo delay decreases: 12 ms -> 10 -> 8 -> 6 -> 3 -> capture

**Simmons phantom echo experiment** (Simmons 1973):
- Used electronic delay circuits to create "phantom echoes" at specific delays
- Bats discriminated distance differences as small as **1 cm** (corresponding to **60 usec** echo delay difference)
- Proves bats use pulse-echo delay for target distance

**Acoustic fovea** (mustache bat / Pteronotus):
- An **overrepresentation of a narrow frequency band** (around the bat's CF call frequency) on the **basilar membrane** and in **cortex** -- NOT an area of space in the environment (common exam trap from Discussion 6)
- Each bat species is most sensitive to one frequency band, usually the 2nd harmonic of returning echo (~61 kHz in mustache bat)
- Expanded cochlear area dedicated to this frequency -> more hair cells, sharper tuning
- Very sharp frequency tuning by single neurons (quality factor Q up to 300-400 in horseshoe/mustache bats vs ~100 in little brown bat)

**Specialized auditory cortical areas in mustache bat** (Suga 1989):
1. **Primary auditory cortex**: tonotopic map with huge **DSCF area** (Doppler-shifted CF) representing 60-62 kHz = the auditory fovea
2. **FM-FM area**: detects **echo delays** -> encodes **target distance**
   - Contains **combination-tuned neurons**: respond only to combination of FM1 call pulse + FM2/FM3 echo at a specific delay (Schuller et al. 1991; Kawasaki et al. 1988)
   - Different neurons tuned to different best delays (1.5 ms to 18+ ms)
   - **Topographic map of pulse-echo delay** (= map of target distance; Simmons, Acoustics Today 2017)
   - Arranged topographically: short delays = close targets, long delays = far targets
3. **CF-CF area**: detects **Doppler shift** -> encodes **target velocity**
   - Neurons require combination of CF1 (29.75 kHz) and CF2 (59.26 kHz) to fire (Suga et al., Science 1979)
   - Maps frequency difference between call and echo
   - Both FM-FM and CF-CF are **computational maps** (created by circuit, not inherited from cochlea)

**Echo delay tuning synthesis**: delay tuning is created between IC and FM-FM area. In IC, separate FM1 and FM2 cells fire independently; in FM-FM area, these are combined into delay-tuned responses. Hypothetical circuit uses delay lines from IC to FM-FM area.

## Key Facts / Equations
- Basilar membrane: **3.3 cm** long
- Tonotopy: base = high freq (20 kHz), thick/stiff; apex = low freq (200 Hz), thin/floppy
- Three cochlear chambers: scala vestibuli, scala media, scala tympani
- Organ of Corti sits on basilar membrane, contains inner and outer hair cells
- Hair cell transduction: stereocilia deflection -> tip links stretch -> K+ channels open -> depolarization -> glutamate release onto auditory nerve fibers
- Auditory nerve encoding: frequency = place code (which fibers), loudness = firing rate, timing = phase locking
- Frequency tuning curves: V-shaped, each fiber has a characteristic frequency (CF)
- Central pathway: cochlea -> cochlear nuclei -> superior olive -> IC -> MGN (thalamus) -> A1 -> belt areas
- Tonotopic maps maintained throughout the pathway (Zhang 2002)
- STRFs: IC = simple (brief frequency impulse), A1 = complex (FM sweeps, frequency transitions)
- Belt area neurons: complex feature tuning (monkey calls, Romanski & Rauschecker)
- Songbird forebrain: combination selectivity for syllable sequences in own song (Doupe)
- Human STG: encodes phonemes, not whole words (Chan et al. 2014; Leonard et al. Nature 2024)
- Speech hierarchy: waveform (ear) -> spectrotemporal (IC) -> features (A1) -> phonemes (STG) -> words/meaning (Wernicke's area)
- Broca's area = production; Wernicke's area = comprehension
- Wernicke's aphasia = fluent but meaningless speech (can't understand)
- McGurk effect: vision modifies auditory speech perception (multisensory integration)
- ITD: 0 to ~500 usec (humans), used for low freq; ILD: 0 to ~20 dB, used for high freq
- Monaural spectral cues for elevation/front-back
- Barn owl: 2 degree accuracy; ITD = azimuth, ILD = elevation; 2 usec per degree
- Owl NM cells: monaural, phase-locked to sound pressure peaks
- Owl NL cells: coincidence detectors + delay lines -> topographic ITD map
- ITD map is NOT inherited from cochlea -- computed by circuit architecture
- IC external nucleus (ICX): combines ITD + ILD maps -> map of auditory space
- MSO (mammals) = NL (birds) for ITD computation; LSO for ILD
- Echolocation: Range = c*t/2, c = 330 m/sec, 1m = 6ms delay
- FM bats (Eptesicus): broadband sweeps; CF-FM bats (Pteronotus): constant freq + FM
- Echo delay = distance; Doppler shift = velocity; amplitude = size; flutter = wingbeat
- Simmons 1973: bats discriminate 1 cm (60 usec delay difference)
- Acoustic fovea: overrepresentation of CF frequency on **basilar membrane + cortex** -- NOT an area of space (Discussion 6 trap)
- FM-FM area: combination-tuned neurons for echo delay -> topographic map of target distance; short delays = close, long delays = far
- CF-CF area: combination-tuned neurons for Doppler shift (target velocity); maps frequency difference between call and echo
- Both FM-FM and CF-CF are computational maps (created by circuit, not inherited from cochlea)
- Griffin experiment: ears plugged or lips taped -> echolocation fails
- **STRF** = spectrotemporal receptive field, auditory equivalent of visual RF; higher-level neurons have more complex STRFs
- **MS demyelination application**: right NM demyelinated -> right NM signals arrive late at NL -> owl perceives straight-ahead sound as **LEFT**

## Connections
- [[touch_somatosensory]] -- mechanotransduction in both (hair cells vs skin mechanoreceptors); both use tip links / mechanical gating
- [[basic_neuroanatomy]] -- A1 in temporal lobe (superior temporal gyrus)
- [[center_surround_receptive_fields]] -- STRFs have excitatory/inhibitory subfields analogous to visual center-surround
- [[cortical_plasticity]] -- tonotopic maps can reorganize with experience
- [[innate_behaviors]] -- songbird song learning involves auditory forebrain circuits

## Exam Relevance
Lectures 15-17 (Hearing 1-3). Key testable topics:
- Cochlear anatomy: basilar membrane (3.3 cm), Organ of Corti, three scalae, tectorial membrane
- Frequency decomposition: cochlea as mechanical Fourier transform
- Tonotopy: base = high freq (stiff), apex = low freq (floppy); specific numbers (20 kHz base, 200 Hz apex)
- Hair cell transduction mechanism: tip links, K+ influx, glutamate release
- Auditory nerve triple code: frequency (place), loudness (rate), timing (phase locking)
- Frequency tuning curves and characteristic frequency
- Central auditory pathway (all stations from cochlea to belt areas)
- Tonotopy preserved at every level (Zhang 2002)
- STRFs: what they are, how they differ between IC (simple) and A1 (complex FM sweeps)
- Hierarchical processing: simple features in IC -> complex features in A1 -> call selectivity in belt areas
- Songbird forebrain: combination selectivity for syllable sequences
- Human STG: phoneme encoding, not whole words (Leonard et al. 2024)
- Speech hierarchy: waveform -> spectrotemporal -> phoneme -> word -> meaning
- Broca's area (production) vs Wernicke's area (comprehension); Wernicke's aphasia
- McGurk effect: multisensory speech perception
- ITD vs ILD: ITD for low freq/azimuth, ILD for high freq/elevation (in owls)
- Barn owl: 2 degree accuracy, 2 usec/degree ITD
- NM (monaural phase-locking) -> NL (coincidence detection + delay lines) -> ITD map
- NL/MSO as coincidence detectors; delay lines create topographic ITD map
- Map of auditory space in ICX combines ITD + ILD
- MSO = mammalian analog of NL
- Griffin experiment proves echolocation requires both emission and reception
- FM bats vs CF-FM bats: call structure differences
- Echo delay = distance (Range = ct/2); Doppler shift = velocity
- Three phases of prey approach: search -> approach -> buzz
- Simmons phantom echo: 1 cm / 60 usec resolution
- Acoustic fovea: overrepresentation of echo frequency in cochlea and cortex
- FM-FM area: combination-tuned neurons, topographic map of echo delay (= distance map)
- CF-CF area: combination-tuned neurons for Doppler shift

## Common Mistakes
- The cochlea does frequency DECOMPOSITION (separating complex sounds into component frequencies), not just frequency detection -- it acts like a mechanical Fourier transform
- Base = high frequency (stiff), apex = low frequency (floppy) -- do not reverse this
- Inner hair cells are the primary sensory transducers; outer hair cells primarily amplify -- do not confuse their roles
- Hair cells use K+ (not Na+) for depolarization because the endolymph in scala media is K+-rich
- Phase locking encodes timing of sound pressure peaks -- this is different from firing rate coding of loudness
- STG encodes phonemes, NOT whole words -- word/sentence meaning is processed elsewhere (Wernicke's area and beyond)
- Wernicke's aphasia = fluent but meaningless speech (comprehension deficit); do not confuse with Broca's aphasia (non-fluent, production deficit)
- The McGurk effect shows speech perception is multisensory -- it is NOT purely an auditory phenomenon
- The ITD map in NL/NM is NOT inherited from the cochlear tonotopic map -- it is a novel computation created by circuit architecture (delay lines + coincidence detection)
- Do not confuse NL (nucleus laminaris, birds) with NM (nucleus magnocellularis, birds) -- NM is monaural, NL is binaural
- FM-FM neurons are combination-tuned: they require BOTH the outgoing pulse AND the returning echo -- neither alone is sufficient
- Acoustic fovea is NOT "an area of space" -- it is a cochlear/cortical overrepresentation of a specific frequency. The statement "acoustic fovea is an area of auditory space" is FALSE (Discussion 6 trap)
- MS demyelination of right NM makes owl perceive straight-ahead as LEFT (not right) -- demyelination = slower conduction = signal arrives late = mimics far-side pattern
