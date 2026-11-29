# Daily Targets

Each day lists its reading and build tasks. Tick each task when it is done. Tick a build task only when the code runs or the file is pushed. Sundays are a 1-hour review.

## Week 1 · 23–29 Nov · Qubits and stabilizers

**Mon 23 Nov**

- [x] Read Nielsen & Chuang 2.1–2.2: qubit states and the Bloch sphere
- [x] Create the GitHub repo
- [x] Set up the Python environment
- [x] Install NumPy, Stim, PyMatching and CUDA-Q
- [x] Run one CUDA-Q kernel on GPU 1

**Tue 24 Nov**

- [x] Read N&C 4.1–4.2: single-qubit gates, Pauli matrices, Hadamard and phase gates
- [ ] Write the NumPy state-vector simulator core
- [ ] Add single-qubit gates to the simulator

**Wed 25 Nov**

- [ ] Read N&C 4.3: CNOT and tensor products
- [ ] Add two-qubit gates to the simulator
- [ ] Make and check a Bell state

**Thu 26 Nov**

- [ ] Read N&C 2.2: measurement and the Born rule
- [ ] Add sampled measurement to the simulator
- [ ] Run a 5-qubit GHZ state
- [ ] Plot the GHZ histogram

**Fri 27 Nov**

- [ ] Study the Pauli group and commutation rules
- [ ] Write a Pauli-string class that multiplies strings
- [ ] Add a commutation check to the class

**Sat 28 Nov**

- [ ] Read N&C 10.5.1–10.5.2: the stabilizer formalism
- [ ] Time GHZ states of 5–25 qubits on your simulator
- [ ] Time the same states on the CUDA-Q CPU and GPU targets
- [ ] Plot the times
- [ ] Push to GitHub

**Sun 29 Nov**

- [ ] Write the weekly note "What a stabilizer is, in my own words"

## Week 2 · 30 Nov–6 Dec · Codes and threshold

**Mon 30 Nov**

- [ ] Read Pesah blog part 1
- [ ] Read N&C 10.1: the bit-flip code
- [ ] Code the repetition code in NumPy: encode, add flips, majority vote
- [ ] Plot logical error against p

**Tue 1 Dec**

- [ ] Read Gottesman thesis ch. 3: stabilizer codes and syndromes
- [ ] Work through the Stim notebook: circuits part
- [ ] Work through the Stim notebook: sampling part

**Wed 2 Dec**

- [ ] Study the Shor and Steane codes
- [ ] Study code distance
- [ ] Generate Stim's repetition-code memory circuit
- [ ] Sample detection events from the circuit

**Thu 3 Dec**

- [ ] Read Pesah blog part 2: toric and surface codes
- [ ] Draw the d = 3 rotated surface code by hand
- [ ] Draw the same code with Stim's circuit diagram

**Fri 4 Dec**

- [ ] Read Fowler et al. sections I–III: the threshold idea
- [ ] Run the repetition-code sweep at d = 3, 5, 7 over p
- [ ] Decode the sweep with PyMatching

**Sat 5 Dec**

- [ ] Read Fowler et al. section IV: logical operators
- [ ] Make a clean threshold plot for the repetition code
- [ ] Write the README section
- [ ] Push to GitHub

**Sun 6 Dec**

- [ ] Write the weekly note "Why bigger codes help only below threshold"

## Week 3 · 7–13 Dec · Noise and matching

**Mon 7 Dec**

- [ ] Study code-capacity, phenomenological and circuit-level noise
- [ ] Learn Stim's noise channels
- [ ] Add circuit-level noise to the repetition-code circuit

**Tue 8 Dec**

- [ ] Read the Stim paper: detectors, observables and detector error models
- [ ] Export a detector error model
- [ ] Count and inspect its error mechanisms

**Wed 9 Dec**

- [ ] Study matching graphs and MWPM
- [ ] Read the sparse blossom paper intro
- [ ] Decode the repetition-code model with PyMatching

**Thu 10 Dec**

- [ ] Study the rotated surface-code memory experiment
- [ ] Build the d = 3 surface code with circuit-level noise
- [ ] Measure the logical error rate at p = 0.001

**Fri 11 Dec**

- [ ] Read the sinter docs
- [ ] Set up a sinter sweep for d = 3, 5, 7 and p = 0.002–0.012
- [ ] Run the sweep on all CPU cores

**Sat 12 Dec**

- [ ] Make the surface-code threshold plot
- [ ] Find the crossing and compare it with the published 0.5–1%
- [ ] Draft the Gate 1 note
- [ ] Push to GitHub

**Sun 13 Dec**

- [ ] Write the weekly note "What the decoder actually sees"

## Week 4 · 14–20 Dec · CUDA-Q and Gate 1

**Mon 14 Dec**

- [ ] Read the CUDA-Q docs: kernels, qubit allocation and sample
- [ ] Write a Bell kernel on the nvidia target
- [ ] Write a GHZ kernel and run it on GPU 1

**Tue 15 Dec**

- [ ] Read the CUDA-Q docs: observe, spin operators and Hamiltonians
- [ ] Compute the expectation value of a small Ising Hamiltonian

**Wed 16 Dec**

- [ ] Read the CUDA-Q QAOA tutorial
- [ ] Run the Max-Cut QAOA example end to end

**Thu 17 Dec**

- [ ] Write your remittance-routing QUBO as a CUDA-Q spin Hamiltonian
- [ ] Check the Hamiltonian on a tiny case by hand

**Fri 18 Dec**

- [ ] Run routing QAOA on the CPU target
- [ ] Run routing QAOA on the GPU target
- [ ] Make a table of run time against qubit count

**Sat 19 Dec**

- [ ] Read Google's below-threshold paper: intro and figures 1–3
- [ ] Push the threshold plot with a README
- [ ] Push the QAOA port with a README

**Sun 20 Dec**

- [ ] Gate 1 review: pass, or cut items from the Risks list

## Week 5 · 21–27 Dec · Decoder families (holiday week)

**Mon 21 Dec**

- [ ] Study the decoder families: MWPM, union-find, BP+OSD and neural
- [ ] Note the 1 µs-per-round latency budget
- [ ] Time PyMatching per shot at d = 3–11 on the CPU

**Tue 22 Dec**

- [ ] Read Delfosse & Nickerson sections 1–3
- [ ] Code a union-find data structure with path compression
- [ ] Write unit tests for the data structure

**Wed 23 Dec**

- [ ] Study cluster growth and the peeling decoder
- [ ] Code the union-find decoder for the surface code under code-capacity noise

**Thu 24 Dec (light day, 2 h)**

- [ ] Compare union-find with PyMatching accuracy at d = 3 and 5

**Fri 25 Dec**

- [ ] Christmas, day off

**Sat 26 Dec (light day, 3 h)**

- [ ] Read Roffe et al. 2020 intro: BP+OSD and qLDPC codes
- [ ] Write a one-page note on where each decoder fits

**Sun 27 Dec**

- [ ] Write the weekly note "Speed against accuracy in decoders"

## Week 6 · 28 Dec–3 Jan · GPU decoding (holiday week)

**Mon 28 Dec**

- [ ] Read the Numba CUDA docs: threads, blocks, warps and memory levels
- [ ] Write a vector add in Numba on GPU 1
- [ ] Write a reduction in Numba on GPU 1

**Tue 29 Dec**

- [ ] Learn CuPy arrays and custom kernels
- [ ] Move a batch of Stim syndromes to the GPU
- [ ] Compute syndrome weights on the GPU

**Wed 30 Dec**

- [ ] Read the CUDA-QX QEC docs: codes and decoder API
- [ ] Install the QEC library
- [ ] Run the library's decoder example

**Thu 31 Dec (half day)**

- [ ] Decode 1 million shots with the library's GPU decoder
- [ ] Record shots per second

**Fri 1 Jan**

- [ ] New Year, day off

**Sat 2 Jan**

- [ ] Plot throughput against batch size and d
- [ ] Run PyMatching on all CPU cores through sinter
- [ ] Compare GPU and CPU throughput on one plot

**Sun 3 Jan**

- [ ] Risk check: confirm you have a GPU throughput number, or apply the Risks response

## Week 7 · 4–10 Jan · Neural decoder

**Mon 4 Jan**

- [ ] Read the AlphaQubit paper: architecture and training data
- [ ] Generate 10 million d = 3 shots in Stim (detection events plus labels)
- [ ] Save the dataset to disk

**Tue 5 Jan**

- [ ] Study CNN and transformer layouts for syndrome data
- [ ] Write the PyTorch dataset and loader
- [ ] Train a baseline MLP on d = 3

**Wed 6 Jan**

- [ ] Train a CNN or small transformer on d = 3 on GPU 1
- [ ] Compare its logical error rate with PyMatching

**Thu 7 Jan**

- [ ] Learn mixed-precision training on the RTX 4090
- [ ] Generate d = 5 data on the CPU
- [ ] Train the d = 5 model on GPU 1

**Fri 8 Jan**

- [ ] Measure inference latency per shot
- [ ] Measure batched throughput

**Sat 9 Jan**

- [ ] Choose the flagship: neural decoder or GPU library benchmark
- [ ] Write a one-page design for the flagship
- [ ] Push to GitHub

**Sun 10 Jan**

- [ ] Write the weekly note "What a neural decoder learns"

## Week 8 · 11–17 Jan · Control stack and Gate 2

**Mon 11 Jan**

- [ ] Read Krantz et al. sections I–III: the transmon, T1 and T2
- [ ] Install QuTiP
- [ ] Simulate T1 decay
- [ ] Simulate a Ramsey experiment

**Tue 12 Jan**

- [ ] Study the drive Hamiltonian, rotating frame and Rabi oscillation
- [ ] Run a Rabi sweep in QuTiP

**Wed 13 Jan**

- [ ] Study leakage and DRAG pulses
- [ ] Simulate a Gaussian pulse on a 3-level transmon
- [ ] Simulate a DRAG pulse and compare leakage to the second excited state

**Thu 14 Jan**

- [ ] Study calibration loops, AWGs, FPGAs and NVQLink
- [ ] Tune the DRAG parameter with scipy.optimize

**Fri 15 Jan**

- [ ] Run the flagship decoder on d = 7 data
- [ ] Fix what breaks

**Sat 16 Jan**

- [ ] Confirm d = 3, 5 and 7 decode on the GPU
- [ ] Record accuracy and throughput against PyMatching
- [ ] Push to GitHub

**Sun 17 Jan**

- [ ] Gate 2 review

## Week 9 · 18–24 Jan · Benchmark harness

**Mon 18 Jan**

- [ ] Design the harness: one config file and sweeps over d and p
- [ ] Write results to CSV

**Tue 19 Jan**

- [ ] Set up accuracy sweeps at d = 3–9 over the p grid
- [ ] Start the overnight run on GPU 1

**Wed 20 Jan**

- [ ] Learn the GPU timing method: warm-up runs and CUDA synchronisation
- [ ] Measure latency per round, per shot
- [ ] Measure latency per round, batched

**Thu 21 Jan**

- [ ] Run a throughput sweep on GPU 0
- [ ] Run a throughput sweep on GPU 1

**Fri 22 Jan**

- [ ] Run d = 11
- [ ] Check GPU memory use

**Sat 23 Jan**

- [ ] Plot logical error against p
- [ ] Plot latency against d
- [ ] Plot throughput against batch size
- [ ] Make one command re-run everything
- [ ] Push to GitHub

**Sun 24 Jan**

- [ ] Write the weekly note with the first headline numbers

## Week 10 · 25–31 Jan · Speed-up, extension, report draft

**Mon 25 Jan**

- [ ] Learn Nsight Systems or the PyTorch profiler
- [ ] Profile the decoder
- [ ] Name the top bottleneck

**Tue 26 Jan**

- [ ] Fix the bottleneck: batching, pinned memory or mixed precision
- [ ] Re-measure latency and throughput

**Wed 27 Jan**

- [ ] Pick the extension: correlated noise or sliding window
- [ ] Implement the extension

**Thu 28 Jan**

- [ ] Run the extension
- [ ] Plot the extension results

**Fri 29 Jan**

- [ ] Write the report intro
- [ ] Write the background section
- [ ] Write the method section

**Sat 30 Jan**

- [ ] Write the results section
- [ ] Write the discussion and limits
- [ ] Finalise the figures

**Sun 31 Jan**

- [ ] Read the full draft once, top to bottom

## Week 11 · 1–7 Feb · Publish and reach out

**Mon 1 Feb**

- [ ] Polish the README: install steps and results table
- [ ] Add a licence
- [ ] Make the repo public

**Tue 2 Feb**

- [ ] Finalise the report
- [ ] Publish the report PDF in the repo
- [ ] Publish the blog version

**Wed 3 Feb**

- [ ] Rewrite the CV to lead with QEC and control
- [ ] Rewrite the LinkedIn profile
- [ ] Post about the project on LinkedIn

**Thu 4 Feb**

- [ ] List 10 target roles or people (NVIDIA, Riverlane, Quantum Machines, Q-CTRL, QuEra, Quantinuum)
- [ ] Send outreach 1
- [ ] Send outreach 2
- [ ] Send outreach 3

**Fri 5 Feb**

- [ ] Send outreach 4
- [ ] Send outreach 5
- [ ] Share the project in QEC communities

**Sat 6 Feb**

- [ ] Write a short note on the CUDA-Q QAOA port as a second portfolio item

**Sun 7 Feb**

- [ ] Log every message sent and every reply

## Week 12 · 8–14 Feb · Buffer and Gate 3

**Mon 8 Feb**

- [ ] Fix gaps that readers or reviewers found

**Tue 9 Feb**

- [ ] Follow up on every message without a reply

**Wed 10 Feb**

- [ ] Add back one item you cut earlier, if time allows

**Thu 11 Feb**

- [ ] Explain the surface code in 5 minutes, out loud
- [ ] Explain MWPM in 5 minutes, out loud
- [ ] Explain your decoder in 5 minutes, out loud

**Fri 12 Feb**

- [ ] Practise CUDA basics questions
- [ ] Walk through your own code as if in an interview

**Sat 13 Feb**

- [ ] Choose the next quarter's focus, for example qLDPC codes or FPGA decoding

**Sun 14 Feb**

- [ ] Gate 3 review
