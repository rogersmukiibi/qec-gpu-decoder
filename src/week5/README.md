# Week 5 · 21–27 Dec · Decoder families (holiday week)

## The point of this week

See the trade-off that the whole project is about: **speed against accuracy**. You'll survey the main decoder families, measure how fast PyMatching really is, and build one fast decoder yourself (union-find) to compare.

## Words you'll meet

- **Union-find (UF):** grows clusters around fired detectors until each cluster can be fixed internally. It is almost linear time and a bit less accurate than MWPM.
- **BP+OSD:** belief propagation plus ordered-statistics decoding. It is the main decoder for qLDPC codes.
- **Latency budget:** the time the decoder may spend per round of syndrome data before it falls behind the hardware.

---

## Mon 21 Dec

**Study the decoder families: MWPM, union-find, BP+OSD and neural**
- *Where:* the intro sections of the four papers in [PLAN.md](../../PLAN.md) (sparse blossom, Delfosse & Nickerson, Roffe et al. 2020, AlphaQubit). The [Error Correction Zoo](https://errorcorrectionzoo.org) also has decoder entries.
- *Done when:* you can fill in a table with one row per family and columns for speed, accuracy, which codes it suits, and whether it runs well on GPUs or FPGAs.

**Note the 1 µs-per-round latency budget**
- *What it means:* superconducting qubits run a round of stabilizer measurement roughly every microsecond. If decoding a round takes longer, unprocessed data piles up and the computation stalls (the "backlog problem").
- *Where:* search "decoding backlog problem Terhal". See also the real-time decoding section of Google's 2024 paper.

**Time PyMatching per shot at d = 3–11 on the CPU**
- *What it means:* the time to decode one shot, and one round (time ÷ rounds), as d grows. Fix one p (for example 0.001) and write it down.
- *Where:* `time.perf_counter()` around `matching.decode_batch(...)` on a batch, then divide by shots. Also try decoding single shots in a loop and compare.
- *Done when:* you have a plot of time per round against d, and you know whether PyMatching on one core meets 1 µs per round at each d.

## Tue 22 Dec

**Read Delfosse & Nickerson sections 1–3**
- *Where:* [arXiv:1709.06218](https://arxiv.org/abs/1709.06218).
- *Get out of it:* the growth/merge loop and why union-find makes merging cheap.

**Code a union-find data structure with path compression**
- *What it means:* a structure that tracks which elements are in the same set. It needs `find(x)` (which set is x in?) and `union(x, y)` (merge two sets). Path compression makes later `find` calls faster.
- *Where:* Wikipedia, "Disjoint-set data structure". CLRS, chapter on disjoint sets. Add union by size or rank as well.

**Write unit tests for the data structure**
- *Where:* `pytest`. Put tests in a `tests/` folder.
- *Done when:* the tests cover new elements being alone, union making `find` agree, unions chaining (a–b and b–c imply a–c), and path compression flattening the tree (check the parent pointers after a `find`).

## Wed 23 Dec

**Study cluster growth and the peeling decoder**
- *What it means:* odd clusters (an odd number of fired detectors and no boundary contact) grow by half an edge per step and merge when they touch. Growth stops when every cluster is even or touches a boundary. Then the **peeling** decoder picks the actual correction inside each cluster.
- *Where:* Delfosse & Nickerson section 3. Peeling: Delfosse & Zémor, [arXiv:1703.01517](https://arxiv.org/abs/1703.01517).

**Code the union-find decoder for the surface code under code-capacity noise**
- *What it means:* code capacity means perfect measurements, so the graph is 2D. Nodes are stabilizers, edges are data qubits.
- *Where:* get the graph from a Stim DEM (one round, data noise only), or build the lattice yourself.
- *Done when:* for every shot, the syndrome of your correction equals the measured syndrome. Test that before measuring accuracy.
- *If stuck:* first make it work for a single error, then for two errors far apart, then for two close together.

## Thu 24 Dec (light day, 2 h)

**Compare union-find with PyMatching accuracy at d = 3 and 5**
- Decode the **same** samples with both.
- *Done when:* you have a small table of logical error rates. Union-find should be a bit worse than PyMatching. If it is better, check for a bug.

## Sat 26 Dec (light day, 3 h)

**Read Roffe et al. 2020 intro: BP+OSD and qLDPC codes**
- *Where:* "Decoding across the quantum LDPC code landscape", [arXiv:2005.07016](https://arxiv.org/abs/2005.07016). The `ldpc` Python package belongs to it.
- *Get out of it:* why matching doesn't work for qLDPC codes (errors flip more than 2 checks), and what BP does instead.

**Write a one-page note on where each decoder fits**
- Use Monday's table, now with your own numbers.

## Sun 27 Dec

**Weekly note: "Speed against accuracy in decoders"**
- Try to answer:
  - What does each family give up to gain speed?
  - Is a slightly less accurate decoder that keeps up with the hardware better than an accurate one that falls behind? Why?
