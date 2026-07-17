# SPEC — GrokLab (2026-07-16)

## Idea
An in-browser mechanistic-interpretability lab that trains a genuine network on modular addition and visualizes **grokking** (delayed generalization) in real time.

## Why (selection scoring)
- **Novelty (3x):** Grokking / mechanistic interpretability is absent from the existing 70+ daily-webapp science labs. Distinct from covered `circuittracelab`, `superposition-lab`.
- **Feasibility (3x):** A small MLP on `(a+b) mod p` trains full-batch in the browser fast enough to watch grokking in ~30–60s.
- **Wow (2x):** You literally watch held-out answers snap correct after a memorization plateau.
- **Learning (2x):** Demonstrates weight decay as the driver of generalization; real AdamW + backprop.
- **Utility (1x):** A teaching tool for a Breakthrough-Technology-2026 topic.

## Trend grounding
Mechanistic interpretability named an MIT Tech Review 10 Breakthrough Technology of 2026; grokking on modular arithmetic is the canonical specimen and heavily discussed by Bay Area interpretability teams (Anthropic/OpenAI/DeepMind).

## Model
Embedding(p×d) → concat(e_a,e_b) → Linear(2d→H) → ReLU → Linear(H→p); MSE vs one-hot; AdamW, decoupled weight decay. Defaults p=13, d=32, H=96, train frac 0.65, wd 2.5, lr 0.02.

## Verification
- Analytic gradients vs finite differences: max rel err ≈ 1e-8 (PASS).
- Grokking reproduced at defaults: train→100% by ~step 500, test→~98% by ~step 1500.
- Headless DOM run of boot + 400 steps + all four panels: no runtime errors.

## Constraints
Single-file index.html, vanilla JS + Canvas, no fetch, `vercel.json = {"cleanUrls": true}`, MIT.
