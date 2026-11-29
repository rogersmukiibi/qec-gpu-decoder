# Week 7 · 4–10 Jan · Neural decoder

## The point of this week

Try the other way to decode on a GPU: **train a neural network** to predict the logical flip from the detection events. By Saturday, decide which of the two paths becomes your flagship, the neural decoder or the GPU library benchmark.

## Words you'll meet

- **Label:** the true observable flip for a shot. Stim gives it to you with `separate_observables=True`.
- **Train / validation / test split:** train on one set, tune on a second, and report only on a third that the model never saw.
- **Mixed precision:** doing most of the maths in 16-bit floats for speed.

---

## Mon 4 Jan

**Read the AlphaQubit paper: architecture and training data**
- *Where:* Bausch et al., [Nature 2024](https://www.nature.com/articles/s41586-024-08148-8). Read the architecture overview and the training section. Skip the experimental-data details.
- *Get out of it:* how they turn stabilizers into inputs (one embedding per stabilizer per round), why they use a recurrent design across rounds, and why they pretrain on simulated data.

**Generate 10 million d = 3 shots in Stim (detection events plus labels)**
- *Where:* `compile_detector_sampler().sample(shots, separate_observables=True)`. Fix the noise model and p, and save them with the data.
- *Done when:* you can say in advance how big the file will be in bytes. Generate a separate test set with a different seed.

**Save the dataset to disk**
- *Where:* `np.save` or `np.savez_compressed`. Bit-packed data (`bit_packed=True`, unpack with `np.unpackbits`) is 8× smaller.
- Add the data folder to `.gitignore`, so you never commit datasets.

## Tue 5 Jan

**Study CNN and transformer layouts for syndrome data**
- *What it means:* a CNN needs a grid, so place each detector at its (x, y, round) position. A transformer needs tokens, so use one token per stabilizer per round.
- *Where:* `circuit.get_detector_coordinates()` gives each detector's position.

**Write the PyTorch dataset and loader**
- *Where:* PyTorch docs, "Datasets & DataLoaders". With data this small you can keep it all in memory as one tensor.

**Train a baseline MLP on d = 3**
- *Where:* `nn.Sequential` of linear layers, `BCEWithLogitsLoss`, and Adam.
- *Done when:* it beats the trivial decoder that always predicts 0. Know that decoder's error rate before you start.

## Wed 6 Jan

**Train a CNN or small transformer on d = 3 on GPU 1**

**Compare its logical error rate with PyMatching**
- *Done when:* you have a table with PyMatching, MLP and CNN/transformer, all on the **same test set**, with error bars.
- *If stuck:* if the model is stuck at the trivial error rate, check the label balance and the learning rate, and try overfitting 1,000 shots first.

## Thu 7 Jan

**Learn mixed-precision training on the RTX 4090**
- *Where:* PyTorch docs, "Automatic mixed precision" (`torch.autocast`). The 4090 supports bfloat16, which usually doesn't need a gradient scaler.
- *Done when:* you've measured the speed-up, and accuracy didn't get worse.

**Generate d = 5 data on the CPU**
- d = 5 needs more data and more detectors per shot. Run it in parallel processes while you do other work.

**Train the d = 5 model on GPU 1**

## Fri 8 Jan

**Measure inference latency per shot**
- *Where:* `model.eval()` and `torch.inference_mode()`. Use batch size 1, run warm-ups first, call `torch.cuda.synchronize()` before stopping the timer, and report the median of many runs.

**Measure batched throughput**
- Large batches, shots per second. Compare with week 6's numbers using the same definition.

## Sat 9 Jan

**Choose the flagship: neural decoder or GPU library benchmark**
- Decide using your numbers. Is the neural decoder close to PyMatching in accuracy? Is its throughput competitive? Can it reach d = 7 by 16 Jan? If unsure, choose the path with fewer unknowns.

**Write a one-page design for the flagship**
- Goal, inputs, method, metrics (accuracy, latency, throughput), baseline, what counts as success, and what you'll cut if it slips.

**Push to GitHub**

## Sun 10 Jan

**Weekly note: "What a neural decoder learns"**
- Try to answer:
  - What information can a network use that a matching decoder ignores?
  - Why might it fail at larger d or at a different p than it was trained on?
