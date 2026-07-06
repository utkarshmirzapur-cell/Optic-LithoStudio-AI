# Optic LithoStudio AI

**A professional desktop design suite for laser direct-write micro-optics lithography — with a built-in, fully offline AI design assistant.**

Optic LithoStudio AI turns optical design intent — lenses, gratings, holograms, security artwork — into production-ready exposure files for industrial maskless lithography systems (including the 4Pico Picomaster platform). Every output is generated locally, validated before it ever touches disk, and delivered at full fabrication resolution.

> 🖥️ Ships as a standalone Windows application — no Python, no installers, no cloud account required.

---

## ✨ Highlights

- **8 specialized design studios** under one roof — each with live preview, guided parameters, and one-click export.
- **Physics-driven generation** — diffraction, Fresnel phase, and grating profile mathematics computed from first principles, not traced from images.
- **Production-grade export pipeline** — every file passes a strict validation gate (format, bit depth, value range, header round-trip verification) before it is accepted. Oversize renders are guarded; nothing silently fails.
- **Local AI assistant** — an embedded chat panel powered by on-device LLMs (via Ollama). It understands the studio you're in, sets parameters for you, accepts screenshots and reference images with vision models, and degrades gracefully to a rule-based engine when no model is running. Zero data leaves the machine.
- **Studio-quality image tooling** — background removal, sub-pixel contour smoothing, Otsu auto-thresholding, despeckling, multi-layer auto-separation, and a vectorizer-style **Select & Trace** workflow with magic-wand, lasso, and polygon selection.
- **Responsive by design** — debounced, resolution-capped previews keep the UI fluid while exports render at full fabrication resolution in the background.

---

## 🎛️ The Studios

| Studio | What it creates |
|---|---|
| **Lens** | Fresnel, aspheric, cylindrical, and spherical lenses; microlens and fly-eye arrays — with companion machine-readable lens recipes |
| **Grating** | Linear, crossed, radial, and circular gratings; dot-matrix holograms with paired parameter maps |
| **DOE** | Beam splitters, spot arrays, diffusers, axicons, vortex elements |
| **Structural Color** | Wavelength-mapped rainbow and color-stripe surfaces |
| **Security** | Microtext, coin-grade guilloche rosettes, hidden-image patterns, fine-line work |
| **Hologram** | Computer-generated holograms via iterative FFT phase retrieval (Gerchberg–Saxton), Fresnel holograms |
| **Stereogram** | Depth-map stereograms and lenticular interlacing |
| **Artwork** | 12 modes — procedural masks and height maps, gem reliefs, image-to-mask conversion, grayscale relief and emboss pipelines, discrete color maps, multi-layer separation, and vector-crisp tracing |

---

## 🤖 The AI Assistant

Every studio embeds a chat dock backed by locally-run language models:

- **Context-aware** — the assistant knows exactly which studio is open and which parameters exist, and works within them.
- **Vision-enabled** — attach an image or take a screenshot; vision-capable models analyze it and propose design parameters.
- **Model-agnostic** — robust parsing handles the quirks of many local model families (Phi, Qwen, Gemma, DeepSeek, LLaVA, and more) interchangeably.
- **Always available** — a lightweight rule engine answers when no LLM is installed, so the assistant never goes dark.
- **Private by construction** — inference runs entirely on localhost.

---

## 🧰 Advanced Image Workflows

- **Image → Mask** — convert any artwork into a clean, fabrication-ready binary mask with alpha-aware edge handling, automatic or manual thresholding, contour smoothing, and structure-preserving cleanup that keeps thin dashes and outline shapes intact.
- **Image → Grayscale / Relief** — full tonal pipeline (levels, gamma, quantization) plus a relief transform that sculpts flat photos into smooth height fields, and an emboss mode with automatic companion-mask export.
- **Image → Multi-Layer** — automatic separation into up to 8 depth bands (Multi-Otsu / K-Means / brightness quantization), with a built-in **layer paint editor** for hand touch-ups before export.
- **Image → Vectorize** — one-click whole-design auto-selection, refineable with selection tools, traced as smooth sub-pixel contours and re-thresholded *after* scaling — so edges stay vector-crisp at any output resolution.
- **Smart background handling** — border-connected background detection at source resolution (any background color, not just white), with a live transparency-checkerboard preview and optional true-alpha PNG companions.

---

## 🏗️ Engineering

- **Python · PySide6 · NumPy** desktop application, packaged with PyInstaller into a self-contained Windows build.
- **Clean layered architecture** — a core engine (file writers, validators, optics math), a generator framework, reusable studio scaffolding, and a themed UI shell are fully decoupled; adding a new design type means adding one generator and one thin studio.
- **Byte-exact file writer** — output headers are constructed by hand and re-read from disk after every export to verify integrity.
- **Validation-first philosophy** — a single export gate enforces format contracts for every generator; a generator can also refuse to export with a clear human-readable reason rather than write a wrong file.
- **Performance engineering** — source decoding and expensive derived data are memoized, so interactive parameter tweaks re-run only cheap array operations instead of reloading files.

---

## 📦 Getting It

The application is distributed as a portable Windows build — unzip and run the executable. No runtime dependencies beyond Windows itself; the AI assistant additionally uses a local Ollama installation if you want LLM features.

> Machine-specific output settings and fabrication recipes are intentionally not documented here.

---

## 📄 License & Contact

Proprietary — all rights reserved. For collaboration, licensing, or fabrication-workflow questions, please open an issue or reach out directly.
