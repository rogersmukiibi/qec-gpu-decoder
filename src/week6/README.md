# Week 6 · 28 Dec–3 Jan · GPU decoding (holiday week)

## The point of this week

Get your **first GPU throughput number**, which is the risk check on 3 Jan. Learn just enough CUDA to understand what a GPU is good at, move syndrome data onto it, and run NVIDIA's CUDA-Q QEC decoders against PyMatching.

## Words you'll meet

- **Thread / block / grid:** a kernel runs many threads. Threads are grouped in blocks, and blocks form a grid.
- **Warp:** 32 threads that run in lockstep. If threads in a warp take different branches, they slow down.
- **Global / shared memory:** global memory is large and slow. Shared memory is small, fast, and shared within a block.
- **Throughput:** shots decoded per second. **Latency:** time for one shot or round.

---

## Mon 28 Dec

**Read the Numba CUDA docs: threads, blocks, warps and memory levels**
- *Where:* Numba's CUDA documentation ("Writing CUDA kernels", "Memory management"). Numba's CUDA support now ships as a separate `numba-cuda` package, so check the current install page. Add it to `requirements.txt`.
- For the concepts, see the NVIDIA *CUDA C++ Programming Guide*, "Programming model" chapter.

**Write a vector add in Numba on GPU 1**
- *Where:* `@cuda.jit`, `cuda.grid(1)`, `cuda.to_device`, `.copy_to_host()`. Launch with `kernel[blocks, threads_per_block](...)`.
- *Done when:* the result matches NumPy for a length that is **not** a multiple of the block size. That tests your bounds check.

**Write a reduction in Numba on GPU 1**
- *What it means:* sum a large array on the GPU. Each block sums its piece in shared memory, then the partial sums are combined.
- *Where:* Numba docs on shared memory (`cuda.shared.array`, `cuda.syncthreads()`). Numba also has a ready-made `cuda.reduce`. Write your own first, then compare.
- *Done when:* it matches `np.sum` (use `np.allclose` for floats) and you've timed it against NumPy for 10⁶ and 10⁸ elements.

## Tue 29 Dec

**Learn CuPy arrays and custom kernels**
- *Where:* CuPy docs, "Basics" and "User-defined kernels" (`ElementwiseKernel`, `RawKernel`). Install the wheel that matches your CUDA version (`nvidia-smi` shows it), and add it to `requirements.txt`.

**Move a batch of Stim syndromes to the GPU**
- *Where:* sample detection events with Stim, then `cp.asarray(...)`. Try `bit_packed=True` to see how much smaller the data gets.
- *Done when:* you know the size in bytes of 10⁶ shots at d = 5, packed and unpacked, and how long the copy takes.

**Compute syndrome weights on the GPU**
- *What it means:* the number of fired detectors per shot.
- *Done when:* it matches the NumPy result. Do it once with plain CuPy array operations and once as a custom kernel.

## Wed 30 Dec

**Read the CUDA-QX QEC docs: codes and decoder API**
- *Where:* [CUDA-QX repo](https://github.com/NVIDIA/cudaqx) and its docs site. Look for `get_code`, `get_decoder`, and the list of available decoders, including which ones run on GPU.
- *Done when:* you can say which decoders it offers, what input format they expect (parity-check matrix? DEM?), and whether they support batch decoding.

**Install the QEC library**
- Look for the `cudaq-qec` package. Check that its version is compatible with your `cudaq` version.

**Run the library's decoder example**
- *Where:* the examples folder in the CUDA-QX repo.

## Thu 31 Dec (half day)

**Decode 1 million shots with the library's GPU decoder**
- *Done when:* you also check **accuracy** against PyMatching on the same shots. A fast decoder that gets the wrong answers is not a result.
- *If stuck:* start with 10⁴ shots and grow.

**Record shots per second**
- Write down what is inside the timer: data copy? setup? Pick one definition, write it down, and keep it for the rest of the project.

## Sat 2 Jan

**Plot throughput against batch size and d**
- *Done when:* you can see where throughput stops growing with batch size (the GPU is saturated).

**Run PyMatching on all CPU cores through sinter**
- *Note:* sinter's timing includes sampling, not just decoding. For a fair decode-only number, also time `decode_batch` yourself across processes.

**Compare GPU and CPU throughput on one plot**
- Label clearly: one GPU against N CPU cores.

## Sun 3 Jan

**Risk check: confirm you have a GPU throughput number, or apply the Risks response**
- Pass if you have at least one honest shots-per-second number for a GPU decoder with checked accuracy.
- If not, follow [PLAN.md](../../PLAN.md): use the CUDA-Q QEC decoders as the base and make your own contribution the benchmark and the extension.
