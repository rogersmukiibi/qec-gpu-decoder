# Week 3 · 7–13 Dec · Noise and matching

## The point of this week

Understand what the decoder actually receives, and get the **surface-code threshold plot**, which is the first half of Gate 1. You'll learn the three noise models, open up Stim's *detector error model* (the decoder's view of the circuit), see how matching turns it into a graph problem, and run a proper sweep with sinter.

## Words you'll meet

- **Detector error model (DEM):** a list of every possible error mechanism, with its probability, the detectors it flips, and the observables it flips. This is all the decoder knows.
- **Matching graph:** nodes = detectors, edges = error mechanisms that flip 1 or 2 detectors. Errors that flip one detector connect it to a "boundary" node.
- **MWPM:** minimum-weight perfect matching. It pairs up fired detectors along the most likely error chains.

---

## Mon 7 Dec

**Study code-capacity, phenomenological and circuit-level noise**
- *What it means:*
  - **Code capacity:** only data qubits get errors, and measurements are perfect.
  - **Phenomenological:** data errors plus measurement results that can be wrong.
  - **Circuit-level:** every gate, reset and measurement can fail, including the ancilla qubits.
- *Why it matters:* the threshold depends heavily on the noise model. Code capacity gives roughly 10% for the surface code, and circuit-level gives roughly 0.5–1%.
- *Where:* Fowler et al. discuss circuit-level noise. A search for "phenomenological noise model surface code" finds short explanations.
- *Done when:* you can say which of the three models your week 2 Saturday plot used.

**Learn Stim's noise channels**
- *Where:* the [Stim gate reference](https://github.com/quantumlib/Stim/blob/main/doc/gates.md), "Noise channels" section: `X_ERROR`, `Z_ERROR`, `DEPOLARIZE1`, `DEPOLARIZE2`, `PAULI_CHANNEL_1`. Also note that `M(p)` is a measurement whose result flips with probability p.
- *Done when:* you can explain in words what `DEPOLARIZE2(0.01) 0 1` does.

**Add circuit-level noise to the repetition-code circuit**
- *What it means:* turn on all four noise arguments of `stim.Circuit.generated` (after Clifford gates, after reset, before measurement, and on data before each round), then print the circuit.
- *Done when:* you can point to each noise instruction in the printout and say which physical fault it models.

## Tue 8 Dec

**Read the Stim paper: detectors, observables and detector error models**
- *Where:* Gidney, "Stim: a fast stabilizer circuit simulator", [arXiv:2103.02202](https://arxiv.org/abs/2103.02202). Also see Stim's `doc/file_format_dem_detector_error_model.md`.
- *Get out of it:* why Stim describes the experiment in terms of detectors rather than raw measurements, and how it builds the DEM by tracking where each possible error propagates.

**Export a detector error model**
- *Where:* `dem = circuit.detector_error_model(decompose_errors=True)`, then print it.
- *Done when:* you can read one line, such as `error(0.001) D3 D7` or one with an `L0`, and say what it means.

**Count and inspect its error mechanisms**
- *Where:* `dem.num_detectors`, `dem.num_observables`, `dem.num_errors`. Loop over `dem.flattened()` and inspect each instruction's targets.
- *Done when:* you have a histogram of how many detectors each error flips. Explain why almost all flip 1 or 2. (This is the reason matching works.)
- *If stuck:* the `^` in some lines is a decomposition into smaller pieces. Read what `decompose_errors` does in the API reference.

## Wed 9 Dec

**Study matching graphs and MWPM**
- *What it means:* each error mechanism becomes an edge with weight log((1 − p) / p), so more likely errors cost less. The decoder finds the lowest-total-weight set of edges that explains every fired detector, then checks whether that set flips the observable.
- *Where:* PyMatching README and docs; Fowler et al. section on decoding.
- *Done when:* you can draw a tiny graph with 4 fired detectors and find the minimum-weight matching by hand.

**Read the sparse blossom paper intro**
- *Where:* Higgott & Gidney, [arXiv:2303.15933](https://arxiv.org/abs/2303.15933), sections 1–2. You don't need the algorithm details.
- *Get out of it:* why plain MWPM is slow and what PyMatching 2 does differently. This is the baseline you'll try to beat on the GPU.

**Decode the repetition-code model with PyMatching**
- *Done when:* you compare against a "do nothing" decoder that always predicts "no flip". PyMatching must beat it by a lot at low p. If it doesn't, something is wired wrong.

## Thu 10 Dec

**Study the rotated surface-code memory experiment**
- *What it means:* prepare a logical state, run d rounds of stabilizer measurement, measure all data qubits, and check whether the logical value survived. `memory_z` protects a Z-basis logical, and `memory_x` protects an X-basis one.
- *Where:* print `stim.Circuit.generated("surface_code:rotated_memory_z", distance=3, rounds=3)` and match it to your drawing from week 2.

**Build the d = 3 surface code with circuit-level noise**
- Set all four noise arguments to p = 0.001.

**Measure the logical error rate at p = 0.001**
- *Where:* you'll need many shots, likely 10⁵–10⁶, to see enough errors.
- *Done when:* you have a number **with an error bar**, and it is below p. If it is higher, check rounds, the noise arguments, and that you compare predictions with the observables correctly.

## Fri 11 Dec

**Read the sinter docs**
- *What it means:* sinter is Stim's sweep tool. You give it a list of circuits, and it samples, decodes, counts errors and stops each point once it has enough errors, using all CPU cores.
- *Where:* the sinter section of the getting-started notebook, and the sinter API reference in the Stim repo (`doc/sinter_api.md`).
- *Key pieces:* `sinter.Task(circuit=..., json_metadata={...})`, `sinter.collect(num_workers=..., tasks=..., decoders=["pymatching"], max_shots=..., max_errors=...)`.

**Set up a sinter sweep for d = 3, 5, 7 and p = 0.002–0.012**
- *If stuck:* sinter uses multiprocessing, so run it as a `.py` script with an `if __name__ == "__main__":` guard rather than in a notebook. Put `d`, `p` and `rounds` in `json_metadata`, because you'll need them for plotting.
- Use `save_resume_filepath=` so a crash doesn't lose results.

**Run the sweep on all CPU cores**
- Start with low `max_errors` (such as 100) to check that it runs, then increase.

## Sat 12 Dec

**Make the surface-code threshold plot**
- *Where:* `sinter.plot_error_rate(ax=..., stats=..., x_func=..., group_func=...)`. Use log axes. Consider plotting error **per round** (look at the `failure_units_per_shot_func` argument), since that is how papers usually report it.

**Find the crossing and compare it with the published 0.5–1%**
- *Done when:* you can name the p where the d = 3, 5, 7 lines cross. If it isn't in the 0.5–1% range, first check that your noise model matches the one in the paper you're comparing with.

**Draft the Gate 1 note**
- Half a page: setup (code, noise model, decoder, shots), the plot, the crossing value, and anything that looks off.

**Push to GitHub**

## Sun 13 Dec

**Weekly note: "What the decoder actually sees"**
- Try to answer:
  - What information is in a DEM, and what is missing from it?
  - Why can the decoder never know the actual error, only a likely one?
  - Why do measurement errors add a time dimension to the matching graph?
