# 🎨 Ming-Image 0.2 Design (Text-to-Image & Multi-Image Edit) in Google Colab

This repository provides a ready-to-use Google Colab notebook for running **Ming-Image 0.2 Design** powered by ComfyUI. Using T4-friendly `int8_convrot` quantized checkpoints and the **Ling Mini 2.0** text encoder, you can generate print-ready posters with crisp typography, create native transparent RGBA PNGs, and edit single or multiple images (up to 8 images at once) in just 12 steps—completely free on a Google Colab T4 GPU.

**🎥 Watch the Tutorial:** [How to Use](https://www.youtube.com/watch?v=MPtau1WMAC8)

**🚀 Run in Colab:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1FdBW49utHrLBZaJmCitLLLU5yIvrJ83K?usp=sharing)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salman02-12/Ming-Image-0.2-Design-in-Google-Colab/blob/main/Ming_Image_0_2_Design_CoinNoin.ipynb)
[![Get Pro](https://img.shields.io/badge/Get%20Pro-PayPal-blue?logo=paypal)](https://www.paypal.com/ncp/payment/Y3EU7ZUMP38QC)

---
<img src="./thumbnail.png" width="100%" />

## ✨ Features Supported in this Notebook

This notebook packages the complete Ming-Image 0.2 Design ComfyUI workflow into 4 automated cells:

1. **⚙️ Setup Environment**: Automatically installs the latest ComfyUI, `aria2`, `uv`, and `xformers` optimized for Google Colab T4 GPUs.
2. **📥 High-Speed Model Downloader**: Uses Aria2c to rapidly fetch all T4-optimized checkpoints:
   * **UNet:** `ming_image_0.2_design_int8_convrot.safetensors`
   * **Text Encoder:** `ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors`
   * **VAE:** `ming_image_vae_bf16.safetensors`
   * **Optional Prompt Enhancer (16.1 GB):** `qwen3.8_27b_w4a8.safetensors` to expand short prompts into structured Figma-style JSON captions.
3. **🎨 Text to Image (Cell 3)**:
   * **Crisp Typography & Graphic Design:** Put exact words inside `"quotes"` to render clean, legible text on posters, menus, and layouts in 12 steps.
   * **Native Transparent PNGs (RGBA):** Generate 4-channel transparent assets directly by prefixing your prompt with `RGBA, 4-channel, transparent background, `.
   * **Flexible Resolution Selector:** Choose from 8 aspect ratios (`1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, `2:3`, `21:9`) and scale from `1 MP` (`1024x1024`) up to `4 MP` (`2048x2048`).
   * **Optional Figma-Style Prompt Enhancer (`ENABLE_PE`):** Let Qwen3.8-27B rewrite brief ideas into detailed multi-layer layout JSON (recommended off on Free T4 to save RAM/disk).
   * **GPU Fallback & Pro Output:** Switch `ATTENTION_BACKEND` between `comfy kitchen attention` and `pytorch attention` if needed, export 8-bit or 16-bit sRGB PNGs, and automatically download results.
4. **🖌️ Single & Multi-Image Edit (Cell 4)**:
   * **Up to 8 Reference Images:** Upload 1 photo for standard editing or select up to 8 images at once for multi-image compositing, restyling, and layout edits.
   * **No Negative Prompt or CFG Needed:** Write plain English instructions (or Ming's Figma-style JSON captions) with fast 12-step LCM sampling.
   * **Smart Reuse & OOM Protection:** Uncheck `UPLOAD_NEW_IMAGES` to re-run your last uploaded image(s) with a new prompt, and toggle `RESIZE_INPUT` (`1`–`4` MP) to safely handle oversized images (>2048px) on a free T4 GPU.

## 🛠️ How to Use

1. Click the **Open in Colab** badge above.
2. Go to **Runtime > Change runtime type** in the top menu and ensure **T4 GPU** is selected.
3. Run **Cell 1 (Setup Environment)** to install ComfyUI and all required packages.
4. Go to **Cell 2 (Download Models)**:
   * Leave `DOWNLOAD_PE_MODEL` unchecked on Free T4 for faster setup and lower disk usage (or check it to download the optional 16.1 GB Qwen3.8-27B Prompt Enhancer).
   * Click **Play** and wait for all models to finish downloading.
5. **To Generate Designs & Images (Cell 3 - Text to Image):**
   * Type your description in `PROMPT` and place any exact text to render inside `"quotes"`.
   * *(Tip for Transparent PNGs)* Start your prompt with `RGBA, 4-channel, transparent background, ` followed by your subject.
   * Pick your `ASPECT_RATIO`, keep `MEGAPIXELS = 1` for fast T4 runs (or raise up to `4` for higher resolution), and click **Play**.
6. **To Edit Images (Cell 4 - Image Edit):**
   * Keep `UPLOAD_NEW_IMAGES` checked to upload 1 to 8 images (or uncheck it to reuse your previously uploaded image(s)).
   * Type your edit instruction in `PROMPT` and click **Play**.
   * *(Tip)* If your image is over `2048x2048` or causes an Out of Memory (OOM) error on T4, check `RESIZE_INPUT` and keep `RESIZE_MEGAPIXELS = 1`. If `comfy kitchen attention` throws an error on your GPU, switch `ATTENTION_BACKEND` to `pytorch attention`.

## 🤝 Credits

* **Notebook Creator:** [@CoinNoin](https://www.youtube.com/@CoinNoin)
* **Base Models:** [Comfy-Org / Ming-Image](https://huggingface.co/Comfy-Org/Ming-Image)
* **Optional Prompt Enhancer:** [Comfy-Org / Qwen3.8-27B](https://huggingface.co/Comfy-Org/Qwen3.8-27B)
* **Core Engine:** [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
