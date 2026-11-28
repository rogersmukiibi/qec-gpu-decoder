# qec-gpu-decoder

A GPU-accelerated decoder benchmark for surface-code quantum error correction, built with CUDA-Q and Stim, benchmarked against PyMatching.

## Goals

- Decode surface-code syndromes on an NVIDIA GPU.
- Measure accuracy (logical error rate against physical error rate), latency per round, and throughput in shots per second.
- Compare every result with PyMatching on CPU.

## Layout

- `PLAN.md`: the 12-week plan and its gates.
- `docs/daily-targets.md`: day-by-day tasks. Tick each task as you finish it.
- `src/`: decoder and simulation code.
- `benchmarks/`: benchmark scripts and their results.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

CUDA-Q needs an NVIDIA GPU and a matching CUDA driver. Long runs: use `CUDA_VISIBLE_DEVICES=1`, because GPU 0 drives the desktop.

## Status

Week 1 in progress (started 23 Nov 2026).
