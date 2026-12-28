# Lowkey Nodes: Free ComfyUI Workflows

Clean, left-to-right ComfyUI workflows built to be readable without two million custom nodes or wire spaghetti. Every workflow includes model download links and folder paths right inside the graph.

- **Patreon (Guides, Pro Packs & Early Access):** https://www.patreon.com/cw/LowkeyNodes
- **Discord (Support & Requests):** https://discord.gg/2UvTuv9hTx

---

## Available Free Workflows

### MiniMax H3 Video (`minimax-h3/`)
24 fps video + synchronized native stereo audio in one pass.
- `1. MiniMax H3 Text to Video.json` (NVIDIA Int8 / Mac BF16 / AMD ROCm FP8)
- `2. MiniMax H3 Image to Video.json` (NVIDIA Int8 / Mac BF16 / AMD ROCm FP8)
- `GGUF/` folder (Dynamic VRAM GGUF versions for 32-64GB Macs & AMD DirectML)

**Required Custom Nodes:**
- `rgthree-comfy`
- `ComfyUI-KJNodes`
- *(GGUF folder only)* `ComfyUI GGUF (molbal's fork)`

**Full setup guide, model links & Mac/AMD notes:**
https://www.patreon.com/LowkeyNodes/posts/free-minimax-h3-179537984

**Need Reference to Video (OmniRef), Multiframe Start/End, Long Clips, or the Standalone HD Video Upscaler?**
Check out the MiniMax H3 Pro Pack on Patreon:
https://www.patreon.com/LowkeyNodes/posts/minimax-h3-pro-179597627

---

## How to Use
1. Download any `.json` file (click the file -> **Download raw file**).
2. Drag and drop it straight into ComfyUI.
3. Follow the **Models** note on the left side of the canvas for exact download links and folder paths.
