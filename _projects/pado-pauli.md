---
layout: page
title: PADO-Pauli — GPU-Accelerated Pauli Propagation
description: A GPU-accelerated, differentiable Pauli-propagation engine for fast variational quantum algorithm simulation, co-developed and publicly released at Norma.
img: assets/img/projects/pado-pauli.png
importance: 1
category: work
related_publications: false
---

**PADO-Pauli** is a GPU-accelerated, autodiff-enabled **Pauli Propagation surrogate** that I co-developed on the Quantum AI Team at [Norma](https://norma.co.kr/) and that we released publicly, free for noncommercial use.

📄 **Paper:** [arXiv:2610.17755](https://arxiv.org/abs/2610.17755) &nbsp;·&nbsp; 📦 **Install:** `pip install padopauli` &nbsp;·&nbsp; 🔗 **Docs, tutorials and reproduction suite:** [github.com/Norma-Q/PADO-Pauli](https://github.com/Norma-Q/PADO-Pauli) (Apache-2.0)

It propagates observables backward through a circuit in the Heisenberg picture, compiling a circuit **once** into reusable sparse tensor maps that can then be evaluated many times — exactly the workload shape of **VQE**, **QAOA** and quantum machine learning. The engine pairs a compiled **C++ backend (a PyTorch C++ extension)** with **native PyTorch autograd**, so gradients flow straight through expectation-value evaluation into any classical layer, with GPU work running on CUDA and ROCm.

{% include figure.liquid loading="eager" path="assets/img/projects/pado-pauli.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Evaluation time against number of qubits for PADO-Pauli, cuPauliProp, Qiskit and PauliPropagation.jl" %}

<div class="caption">Evaluation time for depth-3 grid-Ising QAOA circuits. GPU results are from one NVIDIA A100.</div>

**Highlights**

- **Zero filtering** removes propagated Pauli terms that cannot contribute to the result: ~1.5× faster batched evaluation and 1.4–3.0× lower steady-state memory, with no change to any result.
- **Against NVIDIA cuPauliProp** on one A100 80 GB: **2.7–10.1× faster evaluation**, 3.3–13.3× faster forward and backward passes, **206× higher throughput** on batched inputs, and **3.1× less GPU memory** at 16 qubits (14.5 vs. 45.4 GB) — completing a setting in which cuPauliProp ran out of device memory.
- **Beyond 100 qubits:** reproduces IBM's 127-qubit kicked-Ising utility experiment on a single AMD MI300X with under 0.7 GB of GPU memory (RMS deviation 0.032 from the hardware data). Accuracy is checked against exact statevector simulation up to 28 qubits.
- **Native batched evaluation** of embedding inputs (useful for quantum-native supervised learning), truncation by Pauli weight and coefficient size, noise channels, and quasi-probability sampling.
- **Scaling out:** a hybrid CPU-storage / GPU-compute mode for problems beyond one GPU's memory, a multi-GPU prototype on an 8-GPU NVIDIA Blackwell node, and an initial port to **Tenstorrent Blackhole NPUs (p150a, p300c)**.
- Ships **eight tutorial notebooks**, each with a Korean edition (quickstart, training a compiled program, batched embedding inputs, preset and GPU-budget tuning, quasi-probability sampling, hybrid classical–quantum models), alongside the benchmark and reproduction suites behind the paper.

**Independently tested.** In October 2026 the [SAFE ma-QAOA](https://arxiv.org/abs/2605.23377) workflow built on PADO-Pauli was tested by Korea's Telecommunications Technology Association (TTA) and met every agreed criterion.

PADO-Pauli is also the classical surrogate behind our [SAFE ma-QAOA](https://arxiv.org/abs/2605.23377) method.

_Presented as posters at IEEE Quantum Week (QCE 2026, Toronto; two-page paper in the Poster Track), the ML4QT Symposium 2026 (Waterloo) and the Conference on Quantum Information (CQI 2026, Seoul)._
