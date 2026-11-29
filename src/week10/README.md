# Week 10 · 25–31 Jan · Speed-up, extension, report draft

## The point of this week

Profile the decoder and make it faster. Add one extension beyond the basics (the first thing to cut if you're behind). Draft the technical report.

---

## Mon 25 Jan

**Learn Nsight Systems or the PyTorch profiler**
- *Where:* Nsight Systems: `nsys profile -o out python script.py`, then open the result in the Nsight Systems GUI. PyTorch: `torch.profiler.profile`, then `key_averages().table(...)`.

**Profile the decoder**

**Name the top bottleneck**
- *What to look for:* gaps between kernels (Python overhead), long memory copies between CPU and GPU, one kernel that takes most of the time, or a GPU that sits idle while the CPU prepares data.
- *Done when:* you can say "X% of the time is spent in Y".

## Tue 26 Jan

**Fix the bottleneck: batching, pinned memory or mixed precision**
- *Where:* pinned memory: `tensor.pin_memory()` and `.to(device, non_blocking=True)`. Batching: fewer, larger launches. Mixed precision: see week 7. Look into CUDA graphs if launch overhead dominates.

**Re-measure latency and throughput**
- Use the week 9 harness so that before and after are directly comparable.

## Wed 27 Jan

**Pick the extension: correlated noise or sliding window**
- **Correlated noise:** Y errors flip both X and Z detectors, and standard matching treats them as independent. Search "correlated matching surface code" (for example Fowler, [arXiv:1310.0863](https://arxiv.org/abs/1310.0863)).
- **Sliding window:** decode a long stream of rounds in overlapping chunks, as real-time systems must. See Skoric et al., [arXiv:2209.08552](https://arxiv.org/abs/2209.08552), and Tan et al., [arXiv:2209.09219](https://arxiv.org/abs/2209.09219).
- Pick the one that changes your flagship code the least.

**Implement the extension**

## Thu 28 Jan

**Run the extension** and **Plot the extension results**
- Compare against the version without the extension, on the same samples.

## Fri 29 Jan

**Write the report intro, background and method sections**
- *Where:* look at how the sparse blossom paper and the AlphaQubit paper structure their benchmarks.
- Method must be detailed enough to reproduce: noise model, circuits, decoders, hardware, and timing definitions.

## Sat 30 Jan

**Write the results section**, **Write the discussion and limits**, **Finalise the figures**
- Limits to be honest about: simulated noise only, one GPU against N CPU cores, batched against real-time latency, and the d range.

## Sun 31 Jan

**Read the full draft once, top to bottom**
- Read on paper or out loud. Mark anything unclear, and don't fix it yet.
