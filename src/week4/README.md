# Week 4 · 14–20 Dec · CUDA-Q and Gate 1

## The point of this week

Learn CUDA-Q properly, port your QAOA remittance-routing problem onto the GPU target (the second half of Gate 1), and review whether you're on track.

If you already did some of the CUDA-Q tutorials in week 1, tick those tasks as soon as you can pass their **Done when** checks.

## Words you'll meet

- **Kernel:** a function marked `@cudaq.kernel` that describes a quantum circuit.
- **Target:** the backend a kernel runs on, such as `qpp-cpu` (CPU state vector) or `nvidia` (GPU state vector).
- **Spin operator:** a Hamiltonian written as a sum of Pauli strings, such as `spin.z(0) * spin.z(1)`.
- **QAOA:** alternate a "cost" layer (your problem Hamiltonian) and a "mixer" layer, and tune their angles with a classical optimizer.

---

## Mon 14 Dec

**Read the CUDA-Q docs: kernels, qubit allocation and sample**
- *Where:* [CUDA-Q docs](https://nvidia.github.io/cuda-quantum/), Quick start and "Building kernels". Key calls: `cudaq.qvector(n)`, `h(q[0])`, `x.ctrl(q[0], q[1])`, `mz(q)`, `cudaq.sample(kernel, shots_count=...)`.

**Write a Bell kernel on the nvidia target**
- *Where:* `cudaq.set_target("nvidia")`. Run with `CUDA_VISIBLE_DEVICES=1`.
- *Done when:* counts show only `00` and `11`, about half each.

**Write a GHZ kernel and run it on GPU 1**
- *Done when:* the kernel takes `n` as an argument and works for n = 3 to 25, and `nvidia-smi` shows GPU 1 busy while it runs.

## Tue 15 Dec

**Read the CUDA-Q docs: observe, spin operators and Hamiltonians**
- *What it means:* `cudaq.observe(kernel, H, *args).expectation()` returns ⟨ψ|H|ψ⟩ without sampling noise.

**Compute the expectation value of a small Ising Hamiltonian**
- *What it means:* for example, H = −J Σ ZᵢZᵢ₊₁ − h Σ Xᵢ on 3–4 qubits.
- *Done when:* you test it on states whose answer you know by hand. On |000⟩, each ZZ term is +1 and each X term is 0. On |+++⟩ it's the other way around. Both should match.

## Wed 16 Dec

**Read the CUDA-Q QAOA tutorial**
- *Where:* CUDA-Q docs, Applications section, "Max-Cut with QAOA".
- *Get out of it:* how the cost Hamiltonian is built from the graph edges, what the mixer does, what the layer count changes, and how the optimizer loop is wired (`cudaq.optimizers`, or SciPy).

**Run the Max-Cut QAOA example end to end**
- *Done when:* the most likely bitstring is a valid maximum cut. Check by brute force over all cuts of the small graph in a few lines of Python.

## Thu 17 Dec

**Write your remittance-routing QUBO as a CUDA-Q spin Hamiltonian**
- *What it means:* a QUBO uses binary variables xᵢ ∈ {0, 1}. Qubit operators use Zᵢ with eigenvalues ±1. Substitute xᵢ = (1 − Zᵢ) / 2, expand, and collect terms: quadratic terms become ZZ, linear terms become Z, and constants can be tracked or dropped.
- *Where:* search "QUBO to Ising mapping". Lucas, "Ising formulations of many NP problems" ([arXiv:1302.5935](https://arxiv.org/abs/1302.5935)), section 2.
- *If stuck:* do it on paper for 2 variables first.

**Check the Hamiltonian on a tiny case by hand**
- *Done when:* for a 3–4 variable instance, you loop over every bitstring and compute its cost from the **QUBO** and its energy from the **Hamiltonian**. They match up to one constant offset for every bitstring.

## Fri 18 Dec

**Run routing QAOA on the CPU target** and **Run routing QAOA on the GPU target**
- Same code, only `cudaq.set_target(...)` changes.
- *Done when:* both give the same best bitstring, and it matches the brute-force answer for small sizes.

**Make a table of run time against qubit count**
- *Where:* `time.perf_counter()`. Do one warm-up run before timing, since the first run includes compilation.
- *Done when:* you see a crossover. For small n the GPU is *slower* because of overhead, and for large n it wins. Note the n where it switches.

## Sat 19 Dec

**Read Google's below-threshold paper: intro and figures 1–3**
- *Where:* [arXiv:2408.13687](https://arxiv.org/abs/2408.13687).
- *Get out of it:* what Λ (the error suppression factor going from d to d + 2) means, what they measured for d = 3, 5, 7, and how fast their real-time decoder had to be. The latency figure matters for weeks 5–9.

**Push the threshold plot with a README** and **Push the QAOA port with a README**

## Sun 20 Dec

**Gate 1 review: pass, or cut items from the Risks list**
- Pass if: (1) the surface-code threshold plot for d = 3, 5, 7 shows a crossing near 0.5–1%, and (2) QAOA runs on the GPU target.
- If not, follow the "Cut first" list in [PLAN.md](../../PLAN.md). Write down what you cut and why.
