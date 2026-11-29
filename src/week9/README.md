# Week 9 · 18–24 Jan · Benchmark harness

## The point of this week

Turn your scattered scripts into **one reproducible benchmark**: one config file in, one CSV out, one command to rerun everything. The numbers in your report and on your CV come from this harness, so they need to be trustworthy.

## Code location

The harness lives in `benchmarks/` (see the [README](../../README.md)), not here. Keep this folder for notes and scratch work.

---

## Mon 18 Jan

**Design the harness: one config file and sweeps over d and p**
- *What it means:* the config lists distances, the p grid, the rounds rule, the noise model, decoders, shot limits and seeds. The script loops over every combination.
- *Where:* `tomllib` (built into Python) for TOML, or YAML.
- *Strong hint:* sinter supports **custom decoders**. Subclass `sinter.Decoder` (see the sinter API reference) and you get sweeps, stopping rules and resumable results for free, for every decoder.

**Write results to CSV**
- Suggested columns: decoder, d, p, rounds, shots, errors, logical error rate, seconds, GPU name, git commit.
- *Done when:* a CSV row alone is enough to reproduce its own run.

## Tue 19 Jan

**Set up accuracy sweeps at d = 3–9 over the p grid**

**Start the overnight run on GPU 1**
- *Where:* run it inside `tmux` or with `nohup`, log to a file, and make sure results are saved as you go.
- *Done when:* you can kill the job and restart it without losing finished points.

## Wed 20 Jan

**Learn the GPU timing method: warm-up runs and CUDA synchronisation**
- *What it means:* GPU calls return before the work is done, so without a synchronise you time only the launch. The first runs include compilation and memory allocation, so do warm-up runs first.
- *Where:* `torch.cuda.synchronize()` or CUDA events (`torch.cuda.Event(enable_timing=True)`), and CuPy's `cupy.cuda.Event`. NVIDIA's developer blog has a post on timing CUDA code.
- Report the median and a high percentile (p99), not only the mean.

**Measure latency per round, per shot**
- Batch size 1: time per shot ÷ rounds.

**Measure latency per round, batched**
- Time per batch ÷ (shots × rounds). Make clear in the report that this is amortised, not real-time latency.

## Thu 21 Jan

**Run a throughput sweep on GPU 0** and **Run a throughput sweep on GPU 1**
- GPU 0 also drives the desktop, so expect noisier numbers. Record both, together with the `nvidia-smi` details.

## Fri 22 Jan

**Run d = 11**

**Check GPU memory use**
- *Where:* `torch.cuda.max_memory_allocated()`, CuPy memory pool stats, or watch `nvidia-smi`.
- *Done when:* you know the largest batch that fits at d = 11.

## Sat 23 Jan

**Plot logical error against p**, **Plot latency against d**, **Plot throughput against batch size**
- One script reads the CSV and makes all the figures. Never edit figures by hand.

**Make one command re-run everything**
- A `Makefile`, a shell script, or `python -m benchmarks.run config.toml`.
- *Done when:* a fresh clone plus that one command reproduces the figures.

**Push to GitHub**

## Sun 24 Jan

**Weekly note with the first headline numbers**
- Three or four numbers that you'd put in an abstract, each with its conditions (d, p, hardware, definition).
