# Week 2 · 30 Nov–6 Dec · Codes and threshold

## The point of this week

Get your first **threshold plot**. This is the central idea of QEC: below a certain physical error rate p, making the code bigger makes the logical error rate *smaller*. Above it, a bigger code makes things worse. You'll see it first with a toy (classical repetition code in NumPy), then with real Stim circuits decoded by PyMatching.

By Saturday you should have a plot with one line per distance d = 3, 5, 7, crossing at one point.

## Words you'll meet

- **[[n, k, d]]:** n physical qubits encode k logical qubits, and the code has distance d.
- **Distance d:** the smallest number of single-qubit errors that can change the logical state without being detected. A code corrects up to ⌊(d−1)/2⌋ errors.
- **Syndrome:** the stabilizer measurement results. They tell you *something* went wrong without revealing the logical state.
- **Detector:** in Stim, a comparison of measurements that should always agree when there is no noise. A detector that "fires" (is 1) means an error happened nearby.
- **Logical error rate:** how often the decoder's correction leaves the logical qubit flipped.

---

## Mon 30 Nov

**Read Pesah blog part 1**
- *Get out of it:* why quantum error correction is harder than classical (no cloning, errors are continuous, measuring destroys the state) and why the repetition code still works.
- *Where:* [Pesah, part 1](https://arthurpesah.me/blog/2022-01-25-intro-qec-1/).

**Read N&C 10.1: the bit-flip code**
- *Get out of it:* the 3-qubit bit-flip code measures **parities** (Z₁Z₂ and Z₂Z₃), never the qubits themselves. The two parity bits point to which qubit flipped.
- *Done when:* you can fill in a table of the 4 possible syndromes and the correction each one implies.

**Code the repetition code in NumPy: encode, add flips, majority vote**
- *What it means:* this is a **classical** simulation. No quantum states needed. One logical bit becomes d copies. Each copy flips independently with probability p. Decode by majority vote. A logical error happens when the vote gives the wrong bit.
- *Where to look:* `np.random.default_rng()`, `rng.random(shape) < p` for flips, and `.sum(axis=1)` for counting.
- *Done when:* for p = 0 the logical error rate is exactly 0, and for p = 1 it is exactly 1.
- *If stuck:* simulate many shots at once as an array of shape `(shots, d)`. Don't loop over shots.

**Plot logical error against p**
- *What it means:* x axis p from 0 to 0.5 (or a bit past it), y axis logical error rate, one line each for d = 3, 5, 7, plus the line y = p (no encoding).
- *Done when:* you can answer two questions from the plot. Where do the curves cross? Below that point, does larger d help? Then work out **why** the crossing is where it is.
- *Bonus:* for d = 3, write the exact formula for the logical error rate (when do 2 or more of 3 bits flip?) and overlay it.

## Tue 1 Dec

**Read Gottesman thesis ch. 3: stabilizer codes and syndromes**
- *Get out of it:* a code is defined by a set of commuting Pauli generators. The code space is where all of them equal +1. An error's syndrome is the list of generators it anti-commutes with.
- *Where:* [arXiv:quant-ph/9705052](https://arxiv.org/abs/quant-ph/9705052), ch. 3. Skim the proofs and focus on the definitions and examples.
- *Done when:* you can write the bit-flip code's generators in this notation and get the syndrome of `XII`, `IXI` and `IIX` using the commutation rule from week 1.

**Work through the Stim notebook: circuits part**
- *Where:* [Stim getting-started notebook](https://github.com/quantumlib/Stim/blob/main/doc/getting_started.ipynb). Run it yourself in `src/week2/`, and don't just read it.
- *Get out of it:* building a `stim.Circuit`, printing it, and drawing it with `circuit.diagram(...)`.
- *Done when:* you can build a Bell-state circuit in Stim from memory.

**Work through the Stim notebook: sampling part**
- *Get out of it:* `compile_sampler()` gives measurement results. `DETECTOR` and `rec[-k]` (look back k measurements) define detectors. `compile_detector_sampler()` gives detection events.
- *Done when:* you can sample 10 shots of your Bell circuit and explain why the two columns always match.

## Wed 2 Dec

**Study the Shor and Steane codes**
- *Where:* N&C 10.2 (Shor 9-qubit) and N&C 10.4 (CSS codes, Steane 7-qubit). The [Error Correction Zoo](https://errorcorrectionzoo.org) has short entries for both.
- *Get out of it:* Shor = bit-flip code inside a phase-flip code. Steane = a CSS code where X and Z stabilizers come from the same classical code.
- *Done when:* you can give [[n, k, d]] for both, and say how many stabilizer generators each has (hint: n − k).

**Study code distance**
- *Where:* N&C 10.3 (the quantum error-correction conditions), Error Correction Zoo glossary.
- *Done when:* you can explain why the 3-qubit bit-flip code has distance 3 against X errors but distance 1 against Z errors.

**Generate Stim's repetition-code memory circuit**
- *What it means:* Stim can write standard QEC circuits for you with `stim.Circuit.generated("repetition_code:memory", distance=..., rounds=..., ...)`. A "memory" experiment stores a logical bit for several rounds of stabilizer measurement, then reads it out.
- *Where:* "Generating circuits" in the getting-started notebook. The noise keyword arguments are in the [Python API reference](https://github.com/quantumlib/Stim/blob/main/doc/python_api_reference_vDev.md) under `stim.Circuit.generated`.
- *Done when:* you print the circuit and can point to: the data qubits, the measure qubits, one round of stabilizer measurement, a `DETECTOR` line, and the `OBSERVABLE_INCLUDE` line.

**Sample detection events from the circuit**
- *Where:* `circuit.compile_detector_sampler().sample(shots, separate_observables=True)`.
- *Done when:* with all noise set to 0, every detection event is `False`. With small noise, most are `False` and the ones that fire come in small clusters. Find out what one detector actually compares (two measurements of the same stabilizer in consecutive rounds).

## Thu 3 Dec

**Read Pesah blog part 2: toric and surface codes**
- *Note:* check which part of the Pesah series covers the toric/surface code. If part 2 covers the stabilizer formalism, also read his separate post *"An interactive introduction to the surface code"*, which is the best visual intro to this topic.
- *Get out of it:* qubits on a lattice, X-type and Z-type stabilizers on plaquettes, errors create pairs of "defects" at the ends of error chains, and logical operators are chains that cross the whole lattice.

**Draw the d = 3 rotated surface code by hand**
- *What it means:* a 3×3 grid of data qubits, with stabilizers drawn as squares (4 qubits) in the middle and half-circles (2 qubits) on the boundary, alternating X and Z.
- *Done when:* your drawing passes these checks.
  - Number of stabilizers = n − k (with k = 1).
  - Every X stabilizer overlaps every Z stabilizer on an **even** number of qubits, so they commute.
  - You can draw a logical X and a logical Z, each of weight 3, and they overlap on an **odd** number of qubits.

**Draw the same code with Stim's circuit diagram**
- *Where:* `stim.Circuit.generated("surface_code:rotated_memory_z", distance=3, rounds=1)` and then `.diagram("timeslice-svg")` or `.diagram("detslice-svg")` in Jupyter.
- *Done when:* you can match each stabilizer in your drawing to one in Stim's picture.

## Fri 4 Dec

**Read Fowler et al. sections I–III: the threshold idea**
- *Where:* [arXiv:1208.0928](https://arxiv.org/abs/1208.0928).
- *Get out of it:* the surface-code layout, how stabilizers are measured with ancilla qubits, and why below threshold the logical error falls roughly like (p / p_th)^((d+1)/2).

**Run the repetition-code sweep at d = 3, 5, 7 over p**
- *What it means:* for each (d, p): generate a noisy circuit, sample many shots, and save the detection events and the true observable flips.
- *Where:* use `rounds = d`, a common convention. Choose a p grid on a log scale, for example 10 values from 0.01 to 0.2. For this circuit, you can set all four noise arguments to the same p.
- *If stuck:* write one function `run(d, p, shots)` first and test it on a single point.

**Decode the sweep with PyMatching**
- *What it means:* PyMatching takes the detection events and guesses whether the observable flipped. A logical error is a shot where the guess is wrong. Treat PyMatching as a black box for now (week 3 opens it up).
- *Where:* the getting-started notebook has a full example under "Decoding with PyMatching" (look for a function that counts logical errors). The key calls are `circuit.detector_error_model(decompose_errors=True)`, `pymatching.Matching.from_detector_error_model(...)` and `matching.decode_batch(...)`.
- *Done when:* at very small p you get almost zero logical errors, and the count rises with p.

## Sat 5 Dec

**Read Fowler et al. section IV: logical operators**
- *Done when:* you can explain why a logical operator must stretch from one boundary to the opposite one.

**Make a clean threshold plot for the repetition code**
- *What it means:* log–log axes, x = p, y = logical error rate, one line per d, with error bars.
- *Where:* error bar for a rate r from N shots is about √(r(1−r)/N). Aim for at least ~100 logical errors per point, or the low-p points are just noise.
- *Done when:* the lines cross. Compare the crossing to Monday's NumPy plot. It should be lower, so ask yourself what is different about these circuits.

**Write the README section**
- What you ran (code, noise, d, p range, shots), the plot, and two or three sentences on what it shows.

**Push to GitHub**

## Sun 6 Dec

**Weekly note: "Why bigger codes help only below threshold"**
- Try to answer:
  - A larger code can correct more errors, but it also has more qubits that can fail. How do these two effects trade off?
  - What does the crossing point mean physically?
  - Why is Saturday's crossing lower than Monday's?
