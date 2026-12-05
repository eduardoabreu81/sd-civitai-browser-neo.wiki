# Supported Model Types

## Content types

The **Content type** filter lists the CivitAI types Forge Neo can use. It was last checked against CivitAI's `/api/v1/models` on 2026-12-05.

| Content type | Download folder |
|---|---|
| Checkpoint, UNet | `models/Stable-diffusion` (or `--ckpt-dirs`). UNet files are diffusion-only checkpoints. |
| LORA (includes LoCon and DoRA) | `models/Lora` (or `--lora-dirs`) |
| TextualInversion | `models/embeddings` |
| VAE | `models/VAE` (or `--vae-dirs`) |
| TextEncoder, CLIP, LLM, VisionLanguage | `models/text_encoder` (or `--text-encoder-dirs`), listed in Forge Neo's VAE / Text Encoder menu |
| CLIPVision | `models/ControlNetPreprocessor/clip_vision`, used by the built-in IP-Adapter |
| Controlnet | `models/ControlNet` |
| Upscaler | `models/ESRGAN` |
| Detection | `models/adetailer` |
| Poses | `models/Poses` |
| Wildcards | `extensions/sd-dynamic-prompts/wildcards` |
| AestheticGradient, MotionModule | the folders of their extensions |
| Other | `models/Other` |

UNet, CLIP, LLM and VisionLanguage share the folder (and default-subfolder setting) of Checkpoint and TextEncoder, so the Local Models, Organization and Dashboard tabs list only the folder type.

**Not offered:** Workflows and ComfyWorkflows (ComfyUI workflows) and Hypernetwork (no loader in Forge Neo). Models of these types are hidden from search results too.

## Base models

The **Base model** filter (Browser, Local Models and LoraDex) lists only the architectures Forge Neo can run, either natively or through a Forge Neo extension. CivitAI offers many more base models, but models Forge Neo cannot load are left out on purpose. The list was last checked against CivitAI's `/api/v1/enums` on 2026-12-01.

| Architecture | Filter labels | Folder | Runs in Forge Neo |
|---|---|---|---|
| SD 1.x | SD 1.4, SD 1.5, SD 1.5 Hyper, SD 1.5 LCM | `SD/` | Native |
| SDXL | SDXL 0.9, SDXL 1.0, SDXL 1.0 LCM, SDXL Distilled, SDXL Hyper, SDXL Lightning | `SDXL/` | Native |
| Pony | Pony, Pony V7 | `Pony/` | Native |
| Illustrious | Illustrious | `Illustrious/` | Native |
| NoobAI | NoobAI | `NoobAI/` | Native |
| FLUX.1 | Flux.1 D, Flux.1 Krea, Flux.1 Kontext, Flux.1 S | `Flux.1/` | Native |
| FLUX.2 Klein | Flux.2 Klein 4B, 4B-base, 9B, 9B-base | `Flux.2/` | Native (Klein only, not FLUX.2 Dev) |
| FLUX.3 Klein | Flux.3 Klein, Flux.3 Klein-base | `Flux.3/` | [flux3-image-forge-neo](https://github.com/eduardoabreu81/flux3-image-forge-neo) |
| Krea 2 | Krea 2, Krea 2 Turbo | `Krea/` | Native |
| Wan | Wan Video, Wan Video 1.3B t2v, 14B t2v, 14B i2v 480p / 720p, 2.2 I2V-A14B, 2.2 T2V-A14B, 2.5 T2V, 2.5 I2V | `Wan/` (optional `I2V/`, `T2V/`, `TI2V/` subfolders) | Native (Wan 2.2 14B) |
| LTX | LTXV | `LTX/` | Kept for browsing; [ltx-video-forge-neo](https://github.com/eduardoabreu81/ltx-video-forge-neo) runs the LTX-2 family |
| LTX 2 | LTXV2, LTXV 2.3, LTXV 2.5 | `LTX 2/` | [ltx-video-forge-neo](https://github.com/eduardoabreu81/ltx-video-forge-neo) |
| Qwen-Image | Qwen | `Qwen/` | Native |
| Qwen-Image 2.1 | Qwen 2.1 | `Qwen 2.1/` | Native, or [qwen2.1-forge-neo](https://github.com/eduardoabreu81/qwen2.1-forge-neo) |
| MiniMax H3 | MiniMax H3 (video), MiniMax H3 Image | `MiniMax H3/` | [minimax-h3-forge-neo](https://github.com/eduardoabreu81/minimax-h3-forge-neo) |
| MOSS-Image | MOSS Image (SFT and Base) | `MOSS Image/` | Native (Forge Neo 2.31+), or [moss-image-forge-neo](https://github.com/eduardoabreu81/moss-image-forge-neo) |
| FIBO 2.0 | Fibo 2.0, Fibo 2.0 Turbo | `Fibo/` | [fibo2-forge-neo](https://github.com/eduardoabreu81/fibo2-forge-neo) |
| Ming-Image | Ming Image Design 0.1, Ming Image Design Layer 0.1 | `Ming Image/` | [ming-image-forge-neo](https://github.com/eduardoabreu81/ming-image-forge-neo) |
| Iris 3B | Iris 3B (Hugging Face, ModelScope and local files only; CivitAI has no label) | `Iris 3B/` | [iris-3b-forge-neo](https://github.com/eduardoabreu81/iris-3b-forge-neo) |
| Z-Image | ZImageBase, ZImageTurbo | `Z-Image/` | Native |
| Ernie-Image | Ernie | `Ernie/` | Native |
| Lumina | Lumina | `Lumina/` | Native |
| Anima | Anima | `Anima/` | Native |
| Chroma | Chroma | `Chroma/` | Native |
| Other | Other | — | Catch-all; fully configurable |

**Not in the filter:** SD 2.x and SD 3.x (removed from Forge Neo), FLUX.2 Dev, Wan 2.2 TI2V-5B, the plain **Flux.3** label (API-only on CivitAI), and architectures Forge Neo does not load, such as Stable Cascade, SVD, HunyuanVideo, HiDream, AuraFlow, PixArt and Kolors. Files you already have with a removed label keep their card badge and folder (FLUX.2 Dev stays in `Flux.2/`, Wan 2.2 TI2V-5B in `Wan/`).

**File formats:** `.safetensors`, `.ckpt`, `.gguf`, `.pt`, `.pth`, `.bin`, `.th`, `.vae`, and `.zip` (Wildcards).

> **Krea 2 note:** the `krea2_turbo_fp8_scaled.safetensors` checkpoint requires the Qwen-Image VAE (`qwen_image_vae.safetensors`) and the Qwen3VL 4B text encoder (`qwen3vl_4b_fp8_scaled.safetensors`) rather than FLUX text encoders. Place both files in the Forge Neo `models/text_encoder/` folder.

Custom categories can be defined in **Settings → Model Organization** using a simple JSON pattern list.

---

Related: [Auto-Organization](Feature-Auto-Organization) · [Browser Sources](Feature-Browser-Sources)
