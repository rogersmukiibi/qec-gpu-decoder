# 12-Week Plan: Quantum Control and QEC

Start: Mon 23 Nov 2026. Finish: Sun 14 Feb 2027. Time budget: 30–35 hours per week.

## Goal

By 14 Feb 2027: a public GPU-accelerated QEC decoder benchmark, a technical report, and a portfolio aimed at quantum control and QEC roles.

## Phases

| Weeks | Dates | Focus |
| --- | --- | --- |
| 1–4 | 23 Nov – 20 Dec | Foundations: stabilizers, codes, noise, matching, CUDA-Q |
| 5–8 | 21 Dec – 17 Jan | Decoders, GPU decoding, neural decoder, control stack |
| 9–12 | 18 Jan – 14 Feb | Benchmark harness, speed-up, report, outreach |

## Gates

- **Gate 1 (20 Dec):** Surface-code threshold plot for d = 3, 5, 7 near 0.5–1%. The QAOA remittance code runs on the CUDA-Q GPU target.
- **Gate 2 (17 Jan):** Flagship decoder decodes d = 3, 5, 7 on GPU, with accuracy and throughput against PyMatching.
- **Gate 3 (14 Feb):** Repo, report and CV are public. At least 5 targeted messages or applications sent.

## Risks and what to cut

| Risk | Sign | Response |
| --- | --- | --- |
| Theory takes too long | Week 2 ends without a Stim result | Stop reading proofs. Learn each idea from the Stim notebook and code. |
| GPU work stalls | No GPU throughput number by 3 Jan | Use the CUDA-Q QEC decoders as the base. Make your own work the benchmark and the extension. |
| Shared desktop GPU | Long runs slow the desktop on GPU 0 | Run long jobs on GPU 1 with `CUDA_VISIBLE_DEVICES=1`. |
| Burnout | Two weeks in a row under 20 hours | Drop to the core track. Keep the gates, reduce the extras. |

**Cut first, in this order:**

1. The week 10 extension (correlated noise or sliding window).
2. The union-find decoder in week 5. Use PyMatching as the only baseline.
3. The QuTiP transmon simulation in week 8. Read Krantz et al. only.

**Never cut:** the Stim + PyMatching surface-code simulation, the GPU decoder benchmark, the public repo and report, and the outreach in week 11.

## Resources

- [Nielsen & Chuang, *Quantum Computation and Quantum Information*](http://profmcruz.wordpress.com/wp-content/uploads/2017/08/quantum-computation-and-quantum-information-nielsen-chuang.pdf) (textbook)
- [Gottesman, stabilizer codes thesis](https://arxiv.org/abs/quant-ph/9705052)
- [Pesah, intro to QEC blog series](https://arthurpesah.me/blog/2022-01-25-intro-qec-1/)
- [Fowler et al., surface codes](https://arxiv.org/abs/1208.0928)
- [Error Correction Zoo](https://errorcorrectionzoo.org)
- [Stim](https://github.com/quantumlib/Stim) and its [getting-started notebook](https://github.com/quantumlib/Stim/blob/main/doc/getting_started.ipynb)
- [PyMatching](https://github.com/oscarhiggott/PyMatching) and its [sparse blossom paper](https://arxiv.org/abs/2303.15933)
- [CUDA-Q docs](https://nvidia.github.io/cuda-quantum/) and [repo](https://github.com/NVIDIA/cuda-quantum)
- [Google, QEC below the surface-code threshold](https://arxiv.org/abs/2408.13687)
- [Delfosse & Nickerson, union-find decoder](https://arxiv.org/abs/1709.06218)
- [CUDA-QX (includes the CUDA-Q QEC library)](https://github.com/NVIDIA/cudaqx)
- [AlphaQubit, neural decoding (Nature)](https://www.nature.com/articles/s41586-024-08148-8)
- [Krantz et al., quantum engineer's guide to superconducting qubits](https://arxiv.org/abs/1904.06560)
- [QuTiP](https://qutip.org)
