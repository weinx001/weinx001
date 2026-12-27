# Hi, I'm Bruce Wei

Independent AI developer building [Vidchemy](https://vidchemy.com) - practical,
local-first generative media systems that run on consumer hardware instead of
rented GPUs.

## What I build

- ComfyUI pipelines for image and video generation (Qwen-Image, Wan2.2)
- Serial job orchestration with resumable manifests and bounded long-running jobs
- Automated quality gates for generated video: motion, freeze, black-frame,
  decode-integrity, and human review checkpoints
- End-to-end short-form video assembly with FFmpeg, captions, loudness
  normalization, and delivery-format checks
- Resource-aware inference and reproducible benchmarks on low-memory machines
  (Apple M4 / 16 GB), with ROCm validation on AMD Instinct GPUs in progress

## Featured project

**[local-ai-video-pipeline](https://github.com/weinx001/local-ai-video-pipeline)**
- the public, reproducible subset of my AI short-drama production pipeline:
runnable ComfyUI API orchestration, Wan2.2 action evaluation, long-job controls,
and measured benchmark results. MIT licensed.

## Current focus

- Keyframe-anchored video generation and character consistency
- Motion quality evaluation beyond static-frame checks
- Low-memory inference profiles and honest, measured performance notes
- Turning production workflows into small, documented, reusable tools

## Elsewhere

- Website: [vidchemy.com](https://vidchemy.com)
- Digital products: [kits.vidchemy.com](https://kits.vidchemy.com)
- Contact: bruce001@vidchemy.com
