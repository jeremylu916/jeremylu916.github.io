---
title: "iPINNER: An Iterative Physics-Informed Neural Network with Ensemble Kalman Filter"
collection: publications
category: ai4s
permalink: /publication/2025-ipinner
excerpt: 'An iterative PINN–EnKF framework that couples physics-informed networks with ensemble Kalman filtering for robust parameter and state estimation under uncertainty.'
date: 2026-03-01
venue: 'Journal of Computational Physics 548, 114592'
authors: '<strong>Binghang Lu</strong>, Changhong Mou, Guang Lin'
paperurl: 'https://doi.org/10.1016/j.jcp.2025.114592'
---

**iPINNER** (a.k.a. MoPINNEnKF) embeds a physics-informed neural network inside an ensemble Kalman filter, alternating between PINN-based forward solves and EnKF-based Bayesian updates. The iterative loop yields calibrated uncertainty estimates and robust parameter recovery for noisy, partially-observed PDE systems where pure PINN training is ill-conditioned.
