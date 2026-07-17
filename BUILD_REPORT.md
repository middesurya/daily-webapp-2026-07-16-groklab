# BUILD REPORT — GrokLab (2026-07-16)

**Live:** https://daily-webapp-2026-07-16-groklab.vercel.app
**Repo:** https://github.com/middesurya/daily-webapp-2026-07-16-groklab

## What it is
An in-browser mechanistic-interpretability lab. It trains a genuine 2-layer network
(embedding → concat → ReLU → linear, MSE loss, AdamW + decoupled weight decay) on
`(a + b) mod p` in real time and visualizes **grokking** — the delayed jump from
memorization to generalization — across four live panels.

## Why this topic
- Mechanistic interpretability = MIT Tech Review 10 Breakthrough Technologies 2026;
  grokking on modular arithmetic is its canonical, most visual specimen.
- Absent from the existing 70+ daily-webapp science labs (distinct from circuittracelab / superposition-lab).
- Genuinely computable in-browser and grounded in real, cited papers.

## Engineering notes
- **Gradient correctness:** analytic backprop checked vs central finite differences,
  max relative error ≈ 1.2e-8 (PASS) before any UI work.
- **Loss choice:** cross-entropy memorized but would not grok in a browser-scale step
  budget (train loss → 0, only weight decay acts, transition needs 1e4–1e5 steps).
  Switched to **MSE on one-hot targets** (Gromov 2023) — grokking becomes reliable and
  fast because bounded targets keep a gradient signal that weight decay can steer.
- **Tuning:** default p=13, d=32, H=96, train 65%, wd=2.5, lr=0.02 →
  train 100% by ~step 500, test ~98% by ~step 1500. Verified in Node.
- **Honesty pass:** the clean single-frequency "embedding circle" is a 1-layer-transformer
  result; this ReLU MLP does not produce it. Removed the overclaim, and replaced the weak
  "Fourier concentration" progress panel with a **p² prediction grid** where held-out cells
  visibly snap to correct — robust and true for this model.
- **Verification:** headless DOM/canvas stub ran boot + 400 real training steps + all four
  draw functions with no runtime errors.

## Pitfall logged (see project CLAUDE.md)
Sequential Edit-tool edits to a large file in the OneDrive folder truncated it mid-write
(sync race). Fixed by reconstructing + `node --check`-validating the canonical copy in /tmp
and copying back. Deployed from the /tmp copy.

## Stack
Single `index.html`, vanilla JS + Canvas, no dependencies, no fetch. `vercel.json = {cleanUrls:true}`. MIT.
