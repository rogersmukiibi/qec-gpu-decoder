# Week 8 · 11–17 Jan · Control stack and Gate 2

## The point of this week

Two strands:
1. **Control (Mon–Thu):** understand the physical qubit underneath the codes, which matters for quantum-control roles. Simulate a transmon in QuTiP: decay, Rabi oscillation and leakage-reducing pulses.
2. **Gate 2 (Fri–Sun):** make the flagship decoder work at d = 3, 5 and 7 on the GPU.

If time is short, the [PLAN.md](../../PLAN.md) cut list allows dropping the QuTiP part and only reading Krantz et al.

## Words you'll meet

- **T1:** energy relaxation time (|1⟩ decays to |0⟩). **T2:** coherence time (the superposition loses its phase).
- **Rotating frame:** a view that rotates with the drive, which removes the fast oscillation.
- **Leakage:** the transmon leaving {|0⟩, |1⟩} for |2⟩.
- **DRAG:** a pulse shape with a correction term that cancels leakage.

---

## Mon 11 Jan

**Read Krantz et al. sections I–III: the transmon, T1 and T2**
- *Where:* [arXiv:1904.06560](https://arxiv.org/abs/1904.06560).

**Install QuTiP**
- It is already in `requirements.txt`. Check that `qutip.about()` runs.

**Simulate T1 decay**
- *Where:* QuTiP docs, "Lindblad master equation solver" (`mesolve`). Start in |1⟩ with a collapse operator built from `destroy(2)` and a rate 1/T1.
- *Done when:* you fit an exponential to the excited-state population (`scipy.optimize.curve_fit`) and get back the T1 you put in.

**Simulate a Ramsey experiment**
- *What it means:* a π/2 pulse, wait τ, then another π/2 pulse, with a small detuning. The population oscillates at the detuning frequency and decays with T2*.
- *Where:* the [qutip-tutorials](https://github.com/qutip/qutip-tutorials) repo has worked examples. Add dephasing with a `sigmaz()` collapse operator.
- *Done when:* the oscillation frequency matches your detuning and the fitted decay matches the T2 you set.

## Tue 12 Jan

**Study the drive Hamiltonian, rotating frame and rotating-wave approximation**
- *Where:* Krantz et al. section IV (qubit control).
- *Done when:* you can derive, on paper, the rotating-frame Hamiltonian with detuning and drive amplitude terms.

**Run a Rabi sweep in QuTiP**
- Sweep the pulse length or amplitude and plot the excited-state population.
- *Done when:* the oscillation period matches what the drive amplitude predicts.

## Wed 13 Jan

**Study leakage and DRAG pulses**
- *Where:* Krantz et al. (DRAG section). Motzoi et al., "Simple pulses for elimination of leakage in weakly nonlinear qubits", PRL 103, 110501 (2009).

**Simulate a Gaussian pulse on a 3-level transmon**
- *Where:* `destroy(3)`. Add the anharmonicity term to the Hamiltonian.
- *Done when:* you measure the population left in |2⟩ after a π pulse, and it grows as the pulse gets shorter.

**Simulate a DRAG pulse and compare leakage to the second excited state**
- Add the derivative term on the other quadrature.
- *Done when:* you have a plot of leakage against pulse length for Gaussian and DRAG.

## Thu 14 Jan

**Study calibration loops, AWGs, FPGAs and NVQLink**
- *What it means:* how a real lab turns a pulse design into voltages (AWG = arbitrary waveform generator), where fast classical logic sits (FPGA), and how NVIDIA links GPUs to the control system (NVQLink). Decoders have to fit into this chain.
- *Where:* Krantz et al. (control electronics section), and NVIDIA's NVQLink pages.

**Tune the DRAG parameter with scipy.optimize**
- *Where:* `scipy.optimize.minimize_scalar` over the DRAG coefficient. The objective is the leakage, or 1 − gate fidelity.
- *Done when:* the optimum is close to the analytic value in Motzoi et al.

## Fri 15 Jan

**Run the flagship decoder on d = 7 data**

**Fix what breaks**
- Common problems: hard-coded input sizes, GPU memory, too little training data, and very long runs. Write down each fix, because it goes into the report.

## Sat 16 Jan

**Confirm d = 3, 5 and 7 decode on the GPU**

**Record accuracy and throughput against PyMatching**
- Use one table with d, p, logical error rate (with error bars) and throughput for both decoders.

**Push to GitHub**

## Sun 17 Jan

**Gate 2 review**
- Pass if the flagship decodes d = 3, 5, 7 on the GPU, with accuracy and throughput compared against PyMatching.
- If not, follow the [PLAN.md](../../PLAN.md) response and write down what you cut.
