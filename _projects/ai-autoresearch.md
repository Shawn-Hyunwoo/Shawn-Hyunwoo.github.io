---
layout: page
title: AI-autoresearch — Autonomous Multi-Agent Research
description: An open-source controller that takes one research question through literature review, experiments or proofs, cross-vendor audit and a final report, with human approval at a few checkpoints.
img: assets/img/projects/ai-autoresearch.png
importance: 3
category: work
related_publications: false
---

**AI-autoresearch** is an open-source tool I built as a personal project. Given one research question, language models from different vendors (Claude, Gemini, Codex) carry it through literature review, idea debate, a pilot, the main experiment or proof, a cross-vendor audit and a written report. A person fixes the plan at the start and answers at a few approval points.

🔗 **Code:** [github.com/Shawn-Hyunwoo/AI-autoresearch](https://github.com/Shawn-Hyunwoo/AI-autoresearch) (MIT) &nbsp;·&nbsp; 🖥️ **Showcase:** [interactive page (EN/KO)](https://shawn-hyunwoo.github.io/AI-autoresearch/) &nbsp;·&nbsp; 📂 **Demo runs:** [AI-autoresearch-demos](https://github.com/Shawn-Hyunwoo/AI-autoresearch-demos)

{% include figure.liquid loading="eager" path="assets/img/projects/ai-autoresearch.png" class="img-fluid rounded z-depth-1" zoomable=true alt="AI-autoresearch workflow from research plan to output, with human approval points" %}

**How it keeps results trustworthy**

- The controller, not an agent, runs and scores the experiments. Scoring files are locked read-only and checked by SHA-256 hash, and held-out answers stay outside the agents' workspace.
- The model that writes and the model that refutes or audits come from different vendors.
- Every run works in an isolated clone. The original repository receives one new branch, and only after human approval.

**Four tracks:** testing a new method against baselines, speeding up code without losing accuracy, proving a theorem while another model searches for counterexamples, and reproducing the claims of a paper.

**Public demo runs, including the negative results**

- _Code optimization:_ a sparse matrix–vector product went from 462.456 ms to 1.531 ms. The auditing model found an overflow edge case, and the report narrowed its scope accordingly.
- _Quantum method:_ a classical baseline beat the quantum model on the final held-out set, and the audits led to the advantage claims being retracted.
- _Paper reproduction:_ 7 of 8 claims of the Hutch++ paper were reproduced; the remaining one was reported as not reproduced.
