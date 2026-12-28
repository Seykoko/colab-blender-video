# Blender 3D Video Rendering on Google Colab (Free T4 GPU)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Seykoko/colab-blender-video/blob/main/blender_t4_video.ipynb)

Render `.blend` animations (or generate a 3D demo animation) into `.mp4` videos using **Blender Cycles** on Google Colab's free **NVIDIA T4 GPU** (OptiX / CUDA).

## Quick Start

1. Click the **Open In Colab** badge above.
2. In Colab, go to **Runtime → Change runtime type** and select **T4 GPU**.
3. Run the cells in order:
   - **Step 1:** Check T4 GPU & install Blender LTS (4.5 / 4.2 fallback).
   - **Step 2:** Choose your `.blend` file (upload, Google Drive, or built-in 3D demo scene).
   - **Step 3:** Render frames with Cycles GPU (OptiX/CUDA + Denoising).
   - **Step 4:** Encode frames into `video.mp4` with `ffmpeg`, preview in Colab, and download.
