# Week 1 · 23–29 Nov · Qubits and stabilizers

## The point of this week

Learn the language that the rest of the project uses: qubit states, gates as matrices, measurement, and above all **Pauli strings**. In QEC, stabilizers, errors and logical operators are all written as Pauli strings like `XZZXI`. Stim, PyMatching and every paper assume you can read them.

> **Decision (29 Nov):** the NumPy simulator tasks (Tue–Thu, plus the Sat timing tasks) are skipped. The maths is already familiar, and nothing later depends on the simulator. The Pauli and stabilizer tasks (Fri–Sun) carry into week 2, so keep those.

---

## Mon 23 Nov: done

## Tue 24 – Thu 26 Nov: NumPy simulator (skipped)

**What it would have meant:** a state-vector simulator stores 2ⁿ complex amplitudes, applies gates by matrix multiplication, and measures by sampling outcomes with probability |amplitude|². CUDA-Q does the same thing on a GPU.

**If you come back to it:** the readings (N&C 4.1–4.3 and 2.2) are worth keeping even without the code. The best single exercise is to build a 5-qubit GHZ state in CUDA-Q and explain why only `00000` and `11111` appear.

---

## Fri 27 Nov

**Study the Pauli group and commutation rules**
- *What it means:* the Pauli group on n qubits is every string made of `I, X, Y, Z`, times a phase of ±1 or ±i. Any two Pauli strings either **commute** (AB = BA) or **anti-commute** (AB = −BA). Nothing in between is possible.
- *Why it matters:* a syndrome bit is exactly "does the error anti-commute with this stabilizer?"
- *Where to look:* N&C 10.5.1 (opening pages). [Pesah's blog](https://arthurpesah.me/blog/2022-01-25-intro-qec-1/), the part on the stabilizer formalism.
- *Done when:* you can say whether `XXI` and `ZZI` commute, and whether `XII` and `ZZI` commute, **without writing out matrices**. Find the rule that works by counting positions.

**Write a Pauli-string class that multiplies strings** *(optional, since Stim already has one)*
- *What it means:* store a string such as `"XZI"` plus a phase. Multiply two strings position by position, using single-qubit rules like X·Y = iZ, and track the overall phase.
- *Where to look:* N&C 2.1.3 (Pauli matrices) gives the single-qubit products.
- *Done when:* your results match [`stim.PauliString`](https://github.com/quantumlib/Stim/blob/main/doc/python_api_reference_vDev.md) on random strings. Use `stim.PauliString("XZ") * stim.PauliString("ZZ")` as your answer key.
- *If stuck:* do the phase last. Get the letters right first.

**Add a commutation check to the class**
- *Done when:* it agrees with `stim.PauliString.commutes()` on 100 random pairs.

## Sat 28 Nov

**Read N&C 10.5.1–10.5.2: the stabilizer formalism**
- *What it means:* instead of describing a state by 2ⁿ amplitudes, describe it by the Pauli strings that leave it unchanged (its *stabilizers*). For example, the Bell state is the only state fixed by both `XX` and `ZZ`.
- *Why it matters:* this is how Stim can simulate thousands of qubits, where a state vector stops at about 30. It is also how a QEC code is defined: the code space is the set of states fixed by all its stabilizers.
- *Done when:* you can write the stabilizers of the 3-qubit GHZ state, and explain how they change when you apply an `X` to the first qubit (10.5.2).

**Time GHZ states, time them on CUDA-Q, and plot the times:** skipped with the simulator. *(Optional: time only CUDA-Q CPU against GPU, for 5 to 28 qubits. It takes about 30 minutes and shows the 2ⁿ memory wall.)*

**Push to GitHub**

## Sun 29 Nov

**Weekly note: "What a stabilizer is, in my own words"**
- Half a page. Try to answer:
  - What does it mean for a Pauli string to *stabilize* a state?
  - Why can a few stabilizers describe a state that needs 2ⁿ amplitudes otherwise?
  - If an error E hits a stabilized state, how could you tell that it happened without learning the state itself?
- If you can answer the last question, you are ready for week 2.
