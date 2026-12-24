---
title: "Research"
permalink: /research/
author_profile: true
---

My research spans three closely interacting threads — **Large Language Models &amp; Safety**, **LLM Continual Learning**, and **AI for Science (AI4S)**. The common thread is *how to train large parametric models so that they remain stable, knowledge-preserving, and physically faithful when the world (or the task stream, or the PDE) changes underneath them*.

---

## 🧠 Large Language Models &amp; Safety

I study **post-training** of large language and reasoning models — in particular, how the *geometry* of the optimizer shapes what a model learns, forgets, and refuses.

- **CONTRAMEM** *(NeurIPS-CLEA 2026 Best Paper)* — self-evolving procedural memory for computer-use agents, learned by contrasting trajectories from several models. [[paper]](https://arxiv.org/abs/2608.22533)
- **Chain of Risk** *(arXiv 2026)* — characterizes how chain-of-thought reasoning compounds safety failures in large reasoning models; introduces *adaptive multi-principle steering* as a step-wise mitigation. [[paper]](https://arxiv.org/abs/2605.05678)

<figure>
  <img src="/images/chain-of-risk-fig.png" alt="Chain of Risk diagnosis-control loop diagram." style="max-width:100%;border:1px solid #e6e8eb;border-radius:6px;">
  <figcaption style="font-size:0.9em;color:#4a5159;margin-top:0.4em;"><strong>Chain of Risk.</strong> Stage-wise safety diagnosis of the reasoning trace and final answer feeds adaptive multi-principle steering, which activates only the safety directions relevant to the current hidden state.</figcaption>
</figure>

**Open questions I care about.** When does safety steering trade off against reasoning ability — and can we get both? How do unsafe intermediate steps interact with the spectral geometry of the model's representations?

---

## ♻️ LLM Continual Learning

I design optimizers and training schemes that let **pretrained LLMs keep learning** — absorbing new tasks, domains, and skills while preserving what they already know. My approach combines **spectral / orthogonal gradient projection** with the matrix-aware preconditioning of modern LLM optimizers.

- **OSD** *(ICLR 2027)* — Orthogonal Spectral Descent. Minimizes a linearized loss over a spectral-norm ball while keeping updates orthogonal to a protected subspace from earlier tasks. An earlier version was titled *Muon-OGD*. [[paper]](https://arxiv.org/abs/2605.08949)

<figure>
  <img src="/images/osd-fig1.png" alt="OSD overview: continual task stream, projected Euclidean update, and spectral-norm update combined." style="max-width:100%;border:1px solid #e6e8eb;border-radius:6px;">
  <figcaption style="font-size:0.9em;color:#4a5159;margin-top:0.4em;"><strong>OSD.</strong> Dual corrections shift the momentum matrix before the matrix-sign operation, so the Muon-like update respects the protected subspace.</figcaption>
</figure>

**Open questions I care about.** What is the right notion of "task subspace" for an LLM whose parameters are tied to language? Can spectral projections be made cheap enough to run at every step of post-training? How do we certify forgetting bounds without storing replay buffers?

---

## 🧪 AI for Science (AI4S)

On the scientific side, I build **physics-informed and operator-learning** methods for PDEs — including the *nonlocal*, *high-dimensional*, and *stiff* regimes where classical solvers struggle — together with the optimization machinery needed to train them.

- **RSI-PDEbench** *(arXiv 2026)* — a benchmark for self-improving agents in PDE solving. [[paper]](https://arxiv.org/abs/2611.14949)
- **fPINN-DeepONet** *(JCP 2025)* — operator learning for multi-term time-fractional mixed diffusion–wave equations. [[paper]](https://doi.org/10.1016/j.jcp.2025.114184)
- **iPINNER** *(JCP 2026)* — iterative PINN training coupled with ensemble Kalman filtering for calibrated parameter and state estimation. [[paper]](https://doi.org/10.1016/j.jcp.2025.114592)
- **AdamFLIP** *(arXiv 2026)* — adaptive feedback-linearization optimizer enforcing hard constraints in PINN training. [[paper]](https://arxiv.org/abs/2605.08408)

<figure>
  <img src="/images/adamflip-fig.png" alt="AdamFLIP algorithm: feedback-linearization-corrected Adam update for hard-constrained PINN training." style="max-width:100%;border:1px solid #e6e8eb;border-radius:6px;">
  <figcaption style="font-size:0.9em;color:#4a5159;margin-top:0.4em;"><strong>AdamFLIP.</strong> A closed-form feedback-linearization multiplier projects the raw gradient onto the constraint tangent before standard Adam momentum and adaptive-step bookkeeping — enforcing the hard constraint <code>h(θ) = 0</code> step-by-step rather than via a soft penalty.</figcaption>
</figure>

- **Muon with Spectral Guidance** *(JCP 2026)* — Muon augmented with spectrum-aware step sizes for stiff, multi-scale scientific-ML objectives. [[paper]](https://doi.org/10.1016/j.jcp.2026.115231)
- **Neural-POD** *(arXiv 2026)* — plug-and-play neural-operator framework for infinite-dimensional functional nonlinear proper orthogonal decomposition. [[paper]](https://arxiv.org/abs/2602.15632)
- **Morephy-Net** *(CMAME 2026)* — evolutionary multi-objective search with replica exchange for training physics-informed neural operators. [[paper]](https://doi.org/10.1016/j.cma.2026.119123)
- **NSGA-PINN** *(Algorithms 2023)* — multi-objective NSGA-II training for PINNs; mitigates loss-balancing pathologies. [[paper]](https://doi.org/10.3390/a16040194)

**Open questions I care about.** Can a single foundation operator model transfer across PDE families? How do we get rigorous a-posteriori error estimates for neural surrogates? What is the right inductive bias for fractional / nonlocal operators?

---

## Co-authors

- **[Guang Lin](https://www.math.purdue.edu/~lin491/)** — Associate Dean for Research; Moses Cobb Stevens Professor of Mathematics and Mechanical Engineering, **Purdue University**
- **[Na Li](https://nali.seas.harvard.edu/)** — Winokur Family Professor of Electrical Engineering and Applied Mathematics, **Harvard University**
- **Changhong Mou** — Assistant Professor, Department of Mathematics &amp; Statistics, **Utah State University**
- **Zhaopeng Hao** — School of Mathematics, **Southeast University**, China
- **Runyu (Cathy) Zhang** — **MIT**
- **Xiaomin Li** — **Harvard University**

---

📄 A full list of papers is on the [Publications page](/publications/). My most up-to-date record is on [Google Scholar](https://scholar.google.com/citations?user=EFPK9yoAAAAJ&amp;hl=en).
