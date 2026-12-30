# Consistency checks (working notes)

These are the three checks I run first when a workflow will not hold a character. Details are filled in from real test runs; nothing here is copied from client work.

## 1. Identity anchor
- Is the identity/reference signal identical across runs?
- Is it strong enough to survive pose and background changes, without freezing the image?

## 2. Locked variables
- Seed strategy: fixed for comparison, varied only after the setup is proven.
- Sampler, steps, CFG, and size: change one variable at a time and record it.

## 3. Upscale and repair
- Compare face before/after upscale; if it drifts, lower denoise or repair at a smaller scale first.
- Check outfit details separately from face — they often break at different stages.

## Recording a run
For every sample worth keeping, record: models, prompt, seed, size, sampler settings, and what changed from the previous run.
