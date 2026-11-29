---
layout: page
title: "W-XDGAN: Unpaired Cross-Domain Translation"
description: Overhauling XGAN with 1-Lipschitz continuity, spectral normalization, and denoising autoencoders for facial translation.
img: assets/img/publication_preview/wave-mechanics.gif
importance: 1
category: research
related_publications: true
github: https://github.com/IAmigos/avatar-image-generator
---

### Overview

Unsupervised cross-domain translation between natural human portraits (VGG-Face) and stylized cartoon avatars (CartoonSet) presents significant challenges due to discriminator saturation and latent drift in dual-encoder shared latent bottlenecks. Standard XGAN relies on a Binary Cross-Entropy domain classifier with gradient reversal; however, vanishing gradients in the classifier lead to unstable training dynamics and mode collapse.

Mentored by **Prof. Pablo Fonseca** (visiting researcher at UdeM / Mila under Yoshua Bengio), our team developed **W-XDGAN** to enforce well-behaved loss landscapes and rigorous mathematical constraints.

### Key Architectural Innovations

1. **1-Lipschitz Domain Critic:** Reformulated the domain adversarial objective using the Wasserstein distance with gradient penalty (WGAN-GP), enforcing 1-Lipschitz continuity on the latent critic to eliminate vanishing gradients and maintain consistent domain alignment.
2. **Output Critic Optimization:** Replaced the standard output discriminator with a WGAN-GP critic to stabilize the adversarial generator loss.
3. **Spectral Normalization:** Enforced spectral bounds across convolutional layers to bound matrix operator norms and prevent unbounded weight explosion.
4. **Decoupled Denoising Autoencoder:** Integrated a decoupled denoising autoencoder that filters out high-frequency visual artifacts without backpropagating corrupted adversarial gradients into the generator.

### Quantitative Results & Latent Geometry

- **Fréchet Inception Distance (FID):** Reduced FID from baseline XGAN's **159.36** down to **60.43** (and **55.30** with domain-specific data augmentation), substantially outperforming UNIT (FID 114.25).
- **Semantic Correspondence:** Latent space t-SNE projections paired with Silhouette Distance (SD = 0.01) quantitatively confirmed that synthesized translations preserve identity attributes from source portraits while shifting cleanly across domains.

This work was presented at the **LatinX in AI Research Workshop at CVPR 2022 (IEEE CVPRW 2022)**.

[View Code on GitHub](https://github.com/IAmigos/avatar-image-generator){: .btn .btn-sm .z-depth-0}
[Read IEEE Paper](https://doi.org/10.1109/CVPRW56347.2022.00158){: .btn .btn-sm .z-depth-0}
