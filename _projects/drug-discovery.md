---
layout: page
title: Quantum Generative Models for Drug Discovery
description: An anchor-based hybrid generative model in which a 16-qubit circuit produces the generator's output, benchmarked against a parameter-matched classical head and replayed on IBM quantum hardware.
importance: 2
category: work
related_publications: false
---

At [Norma](https://norma.co.kr/)'s Quantum AI Team I lead a research line on **hybrid quantum–classical generative models** for *de novo* drug design, targeting **KRAS G12D** inhibitor candidates. *(Internal project — no public repository.)*

**What the circuit actually does.** In most hybrid quantum GANs the circuit supplies the generator's *input* noise, which makes its contribution almost impossible to isolate. I moved the circuit to the generator's *output* instead. Molecules are encoded by a sequence autoencoder into a 64-dimensional latent space, arranged as a 4×16 array; a 16-qubit parameterized circuit — 5 encoding layers, 176 trainable angles, 75 two-qubit gates, 64 Pauli expectation values read out — maps that readout to a unit direction, and a separate scalar sets the step length. Generation is therefore a *displacement* from the latent position of an existing molecule, not a draw from a prior. Training is Wasserstein-GAN with gradient penalty, and the quantum head is evaluated as an exact state-vector simulation rather than a compiled surrogate.

**The control is matched, and the comparison is one seed.** The classical control replaces only the circuit with a small dense head, leaving 65,949 trainable parameters against the quantum head's 66,016 — the two generators differ by well under one part in a thousand. Both ran 72 epochs from the same seed. **This is a single-seed comparison and it is not evidence of quantum advantage**; I have not yet run repeated seeds, and the two external test splits remain locked.

**What a fixed 10,000-sample evaluation showed.** Raw validity was effectively a tie: 85.27% quantum against 84.24% classical. The separation appears further down the pipeline — 78.16% versus 71.93% for molecules that were simultaneously valid, novel, and inside the property gate, 7,624 versus 7,022 unique candidates, and 6,233 versus 3,931 distinct novel scaffolds. The quantum head also copied its anchor less often (0.29% versus 1.05%). Scaling generation to 100,000 samples per model preserved the scaffold gap, 47,622 versus 29,830. None of this comes for free: the quantum run took 1,328.2 minutes of training against 173.7 for the classical one, roughly 7.6×.

**Where the classical head wins.** Perturbing generated latent vectors isotropically and re-decoding them, the classical model's molecules were slightly more robust — 72.4% recovered the same molecule at an L2 radius of 0.2, against 69.2% for the quantum model. Together with the tied raw validity, that is the honest shape of the result: the quantum head buys structural diversity, not reconstruction stability, and buys it at a large compute premium.

**On real hardware.** I fixed 10,000 generated inputs and replayed them on IBM's `ibm_phoenix` processor (Nighthawk r2) across 16 qubits at 1,024 shots per circuit, in two conditions. With all mitigation off, 88.79% of inputs decoded back to the same molecule as the exact simulation, at a mean expectation-value error of 0.041. With error tailoring — XY4 dynamical decoupling plus gate and measurement twirling, **no zero-noise extrapolation** — that rose to 92.65% at an error of 0.030, a net recovery of 386 molecules on a paired per-input comparison. The caveat belongs next to the number: the two jobs ran eight days apart on different physical qubit chains, so calibration drift is folded into the gap and the comparison is not a clean mitigation-only contrast.

**Validation of the autoencoder itself** is narrower than it looks from the outside. A contiguous audit of 350,000 training rows reproduced 349,990 of them exactly (99.997%), which I report as a contiguous-segment check rather than a whole-dataset accuracy. The latent decoder, the property gate, and the docking screen all come from work shared with project partners, and the candidate molecules themselves stay internal.

*Work to be presented as "Replacing the generator with a quantum circuit in molecular GANs" at the 2027 Annual Meeting of the Quantum Information Society of Korea (Gangneung, Jan 31 – Feb 3, 2027). Initiated during the KQIC Quantum Internship (NIA, 4th cohort) and continued at Norma; part of an NRF Korea Quantum Computing Challenge effort.*
