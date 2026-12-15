# PNGTuber 4-State Spec & Free Browser Voice Player (Veadotube Mini / OBS Ready)

> **Launch Free Online 4-Frame PNGTuber Player & AI 4-State Maker (No Install, No Sign-In for Free Player):**
> **https://2dvtubermaker.com/pngtuber-maker?utm_source=github.com**

Open reference specification and sample 4-state transparent avatar pack for **Veadotube Mini**, **PNGTuber Plus**, **OBS Studio (`#00FF00` Chroma Key)**, and **standalone offline `.HTML` PNGTuber players**.

## Why This Spec Exists

Creators searching for a browser-based alternative to **Veadotube Mini**, **PNGTuber Plus**, or **Fugitech (Discord Reactive Images)** often hit three common bottlenecks:
1. Misaligned canvas dimensions across expression frames (causing avatar jitter when talking or blinking).
2. macOS OBS Window Capture black screens caused by native OS fullscreen mode.
3. High AI generation pricing ($19/month subscriptions or 150+ credit packs) just to get 4 simple states from 1 character illustration.

**VtuSnap PNGTuber Maker (`https://2dvtubermaker.com/pngtuber-maker?utm_source=github.com`)** solves all three directly in Chrome, Edge, or Safari (including Chromebooks and low-end PCs):
- **Free 2–4 Frame Browser Player ($0, Zero Sign-In, Zero Upload):** Drop your own 2–4 transparent PNGs, enable 100% browser-local Web Audio microphone lip-sync, trigger pure-physics reactions (`1` Nod / `2` Shake / `3` Happy / `4` Shock), capture `#00FF00` OBS viewport-locked fullscreen (`F` / `ESC`), record no-watermark `.webm`, or download a **standalone offline `.HTML` player** that runs in OBS without keeping the website open.
- **AI 4-State Pack Generator (20–30 credits, ~$0.45–$0.67):** Pick from **9 original character archetypes × 6 art styles × 3 gender presentations (162 base combinations)** (30 credits) or upload 1 existing illustration/selfie (20 credits for clean front art / 30 credits for complex backgrounds) to generate 4 pixel-aligned `900 × 1200 px` RGBA PNGs (`04_blinking_open_mouth.png` synthesized locally at **0 extra credits**).

---

## Standard 4-State Veadotube Mini Mapping (`900 × 1200 px` RGBA PNG)

| File Name | Eyes | Mouth | Veadotube Mini Slot | Preview |
| :--- | :---: | :---: | :--- | :---: |
| `01_idle_closed_mouth.png` | Open | Closed | Closed mouth (Idle) | [Sample](samples/01_idle_closed_mouth.png) |
| `02_talking_open_mouth.png` | Open | Open | Open mouth (Talking) | [Sample](samples/02_talking_open_mouth.png) |
| `03_blinking_closed_mouth.png` | Closed | Closed | Closed mouth (Blinking) | [Sample](samples/03_blinking_closed_mouth.png) |
| `04_blinking_open_mouth.png` | Closed | Open | Open mouth (Talking + Blinking) | [Sample](samples/04_blinking_open_mouth.png) |

---

## OBS Studio `#00FF00` Chroma Key Settings (Zero macOS Black Screen)

1. Open [VtuSnap PNGTuber Maker](https://2dvtubermaker.com/pngtuber-maker?utm_source=github.com) (or your exported standalone offline `.HTML`).
2. Select the `#00FF00` Green backdrop and press **`F`** to enter **viewport-locked fullscreen** (avoids macOS native fullscreen black screens in OBS Window Capture).
3. In OBS Studio, add **Window Capture** → right-click → **Filters** → **Chroma Key**:
   - **Key Color Type:** Green (`#00FF00`)
   - **Similarity:** `390–410`
   - **Smoothness:** `75–90`
   - **Key Color Spill Reduction:** `95`

---

## Need Full 12-Layer 2.5D + Webcam Face Tracking + Layered `.PSD`?

- **2D VTuber Model Maker (10–12 Layers, 120fps WebGL, Webcam & Cubism `.PSD`):** https://2dvtubermaker.com/?utm_source=github.com
- **Nano Banana 3 Live2D Online (No-Install Browser Alternative to Local Live2D AI Skills):** https://2dvtubermaker.com/nano-banana-3-live2d?utm_source=github.com

*Disclaimer: Independent community specification maintained by VtuSnap (`2dvtubermaker.com`). Not affiliated with or endorsed by Veadotube, PNGTuber Plus, or Live2D Inc.*
