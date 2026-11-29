---
layout: page
title: "Generative Models for Pest Insect Detection"
description: Empirical benchmark of Conditional DCGAN, WGAN-GP, and C-VAE with t-SNE latent manifold analysis for object detection.
img: assets/img/publication_preview/brownian-motion.gif
importance: 2
category: research
related_publications: true
github: https://github.com/weirdfish23/pest-insects-GAN
---

### Overview

In agricultural vision tasks, especially sticky trap pest monitoring in Peruvian horticulture, fine-grained object detectors suffer from acute class imbalance and severe sample scarcity. Rather than treating generative models as black-box data augmenters, this research conducts a rigorous comparative analysis across **Conditional DCGAN**, **Conditional WGAN with Gradient Penalty (WGAN-GP)**, and **Conditional Variational Autoencoder (C-VAE)** architectures.

Supervised by **Dr. Edwin Villanueva** at **IA-PUCP**, this project formed my undergraduate thesis and yielded publications in **Springer CCIS** and the **LatinX in AI Workshop at NeurIPS 2021**.

### Latent Manifold & Divergence Analysis

To characterize the generative dynamics and coverage of each architecture:

- Mapped **3,500 latent vectors** per model onto 2D projections using t-Distributed Stochastic Neighbor Embedding (t-SNE).
- Quantitatively evaluated mode collapse using **Universal Divergence (UD)** calculated via $k$-nearest neighbor density estimation:
  - **Conditional DCGAN:** Exhibited severe mode collapse ($UD = 7.01$), concentrating density on limited stereotypical features.
  - **Conditional WGAN-GP:** Preserved wide, stable manifold coverage ($UD = 6.56$).
  - **Conditional VAE:** Achieved the most uniform latent density ($UD = 6.50$), though with slightly blurrier synthetic samples.

### Downstream Object Detection Performance

Synthetic samples generated from the learned manifolds were blended into composite field images to train **YOLOv5m** detectors:

- Delivered up to a **+14.6% AUC improvement** for severe minority classes (such as _Liriomyza huidobrensis_).
- Characterized the theoretical representational limits of synthetic manifold augmentation: generative synthesis boosts classification boundaries only when baseline diversity provides sufficient anchor geometry.

[View Code on GitHub](https://github.com/weirdfish23/pest-insects-GAN){: .btn .btn-sm .z-depth-0}
[Read Springer CCIS Paper](https://doi.org/10.1007/978-3-031-04447-2_24){: .btn .btn-sm .z-depth-0}
