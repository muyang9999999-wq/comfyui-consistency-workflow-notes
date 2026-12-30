# ComfyUI Consistency Workflow Notes

Notes from MyLab Studio on building SDXL ComfyUI workflows that keep the **same character consistent** across poses, scenes, and batches — instead of "same prompt, new person" every run.

## What usually breaks consistency first

1. **Identity anchor drift** — the reference/identity signal is too weak, or changes between runs.
2. **Seed and sampler drift** — too many variables change at once, so results are not repeatable.
3. **Upscale / repair face drift** — the base image is fine, but the face changes during upscaling or detailing.

## How a documented workflow helps

A production-ready workflow should ship with its controls written down:

- Required models and custom nodes (with versions where it matters)
- Prompt structure: what to change, what to keep fixed
- Seeds, sampler settings, and image sizes used for the samples
- Sample outputs from the exact setup, so you can verify before you tweak
- Common fixes when consistency breaks (face, outfit, background)

See [docs/consistency-checks.md](docs/consistency-checks.md) for the three checks I run first.

## Sample outputs

Sample images in this repository are from my own test setup. No client material is published here. A concept sample is labeled as such; real workflow outputs are labeled with the setup used.

## Need it tuned to your style?

I build and tune custom ComfyUI workflows on Fiverr — fix / tune your existing workflow from $30, custom builds in the higher packages:

- ComfyUI workflow service: https://www.fiverr.com/s/K3d8LeW
- Studio page: https://www.fiverr.com/mylab_studio

Also available: Chinese–English meeting transcription & structured summaries, human-reviewed: https://www.fiverr.com/s/1EWAeR0
