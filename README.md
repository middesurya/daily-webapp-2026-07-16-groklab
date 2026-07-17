# GrokLab — Watch a Neural Network Suddenly Understand

A single-file, zero-dependency interactive lab that trains a **real 2-layer network live in your browser** on modular arithmetic `(a + b) mod p` and lets you watch **grokking**: long after the network memorizes the training set, it abruptly generalizes to held-out pairs once weight decay forces it to discover the underlying algorithm.

**Live demo:** deployed on Vercel (see the repo's Vercel link).

## What makes it real

There is no pre-baked animation. Every animation frame runs genuine full-batch **AdamW (with decoupled weight decay)** on an actual network:

- each integer `0…p-1` gets a trainable embedding vector,
- embeddings for `a` and `b` are concatenated → ReLU hidden layer → `p` output logits,
- trained with mean-squared error against the one-hot answer.

The analytic backprop gradients were checked against finite differences to a **max relative error ≈ 1e-8** before shipping.

## Four live views

1. **The grokking curve** — train vs held-out accuracy on log-scaled steps; the shaded band is the memorization→generalization gap.
2. **Prediction grid** — every one of the `p²` pairs colored by the model's predicted answer; boxed cells are held-out. Watch them snap to correct as it groks.
3. **Fourier spectrum of embeddings** — periodicity content emerging as the network represents numbers on repeating cycles.
4. **Embedding geometry (PCA)** — the number embeddings reorganizing from a random tangle into structured, periodic geometry.

## Things to try

- Set **weight decay = 0** → the network memorizes forever and never groks (decay is the engine of generalization).
- Lower **train data** toward 40% → longer, more dramatic delay.
- Raise the **modulus** to 17 or 23 → larger grid and richer spectra.

## Science & references

Grokking is a flagship result in **mechanistic interpretability** (MIT Technology Review's 10 Breakthrough Technologies, 2026).

- Power et al. (2022), *Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets*, [arXiv:2201.02177](https://arxiv.org/abs/2201.02177)
- Nanda et al. (2023), *Progress measures for grokking via mechanistic interpretability*, [arXiv:2301.05217](https://arxiv.org/abs/2301.05217)
- Gromov (2023), *Grokking modular arithmetic*, [arXiv:2301.02679](https://arxiv.org/abs/2301.02679) — the MSE 2-layer-MLP analysis this demo follows.

## Tech

Single `index.html`, vanilla JS + Canvas, no dependencies, no network calls. MIT licensed.

Part of the daily-webapp series · 2026-07-16 · github.com/middesurya
