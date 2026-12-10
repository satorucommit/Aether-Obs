# AETHER // Spatial Intelligence & Neural Inference Observatory

A single-file, zero-build interactive frontend architecture showcasing custom WebGL2/GLSL shaders, kinetic typography, cursor-tracking spatial glassmorphism, and interactive LLM inference visualizations.

---

## Overview

**AETHER Observatory** (`index.html`) is a self-contained web experience built without bundlers or build steps. It pairs a real-time Three.js GPU shader canvas with GSAP ScrollTrigger choreography, Lenis smooth scrolling, and interactive simulations of modern Transformer and retrieval pipelines.

---

## Key Features & Interactive Modules

### 1. Real-Time WebGL / GLSL Manifold Engine (`#webgl-canvas`)
- Powered by **Three.js (`0.187.0`)** with custom vertex and fragment shaders.
- Supports three morphing manifold topologies:
  - **Attractor Field** (`ATTRACTOR`)
  - **Hyperbolic Torus** (`TORUS`)
  - **Sparse Lattice** (`LATTICE`)
- Reacts dynamically to scroll progress and pointer movement.

### 2. Monumental Editorial Hero (`#hero`)
- Live telemetry bar displaying real-time FPS, simulated token throughput (`tok/s`), and entropy.
- Kinetic masked typography reveal and quick manifold mode cycler.
- Key metric highlights: `2.0M` context horizon, `38 ms` p95 TTFT, `3.4×` speculative speedup, and `99.4%` citation grounding.

### 3. Live Transformer Self-Attention Lab (`#attention-lab`)
- Interactive **Scaled Dot-Product Attention** visualizer:
  $$\text{Attn}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\tau \sqrt{d_k}}\right)V$$
- **Prompt Presets:** `RAG Grounding`, `Reasoning Trace`, and `AST Synthesis`.
- **Live Controls:** 8-head attention selector (`Head 01`–`08`) and Softmax temperature ($\tau$ from `0.20` to `2.00`).
- **Visualization:** Hover or click any query token ($q_i$) to inspect causal SVG Bézier attention arcs, per-token probability bars, and live Shannon entropy $H(p)$.

### 4. Modular Inference Systems Bento Grid (`#architecture`)
- **Pipeline 01 — Hybrid Retrieval (`Dense + BM25 Reciprocal Fusion`):** Interactive SVG topology tracing a query through `DENSE FAISS` and `SPARSE BM25` into `RERANKER` (RRF $\rightarrow$ Top-5) and `GROUNDED` JSON output.
- **Pipeline 02 — Speculative Decoding Race:** Side-by-side animated comparison of standard autoregressive decoding (1 token/pass) vs. speculative draft + parallel verification ($\gamma = 4$), highlighting accepted vs. resampled tokens.
- **Pipeline 03 — Citation & Provenance Inspector:** Clickable inline claims that display the underlying source document, line range, cosine similarity, and entailment confidence.
- **Pipeline 04 — Spatial Manifold Controller:** Real-time sliders wired directly to the background WebGL shader uniforms (`uCurlFrequency`, `uDisplacement`, `uChromaticShift`) and manifold mode presets.

### 5. Scroll-Scrubbed Manifesto & Runtime Telemetry Matrix (`#manifesto`, `#benchmarks`)
- Scroll-scrubbed editorial manifesto paired with a continuous kinetic telemetry marquee.
- Filterable **Runtime Telemetry Matrix** (`All Tiers`, `Edge / Local`, `Cluster Scale`) detailing quantization, context windows, p95 TTFT, and throughput across `AETHER-9X Frontier`, `AETHER-R1 Reasoner`, `AETHER-Nano 9B`, and `AETHER-Embed Cross-v4`.

### 6. Command Palette (`⌘K` / `Ctrl+K`) & Tactile UI
- Keyboard-accessible command palette (`↑`/`↓`, `Enter`, `ESC`) for jumping to sections or triggering actions.
- Fine-pointer custom spatial cursor with contextual labels, magnetic buttons, and cursor-tracking specular glass cards.

---

## Tech Stack (CDN-Loaded)

| Library / Asset | Version / Source | Purpose |
| :--- | :--- | :--- |
| **Tailwind CSS** | Play CDN | Utility-first styling & custom dark theme tokens |
| **Three.js** | `0.187.0` (ES Module via jsDelivr) | WebGL rendering & custom GLSL manifold shaders |
| **GSAP + ScrollTrigger** | `3.15.1` (cdnjs) | Boot sequence, hero reveal, and scroll-scrubbed animations |
| **Lenis** | `v1` (jsDelivr) | Smooth inertial scrolling |
| **Google Fonts** | `Syne`, `Instrument Serif`, `Plus Jakarta Sans`, `JetBrains Mono` | Editorial display & telemetry typography |

---

## Running Locally

Because `index.html` uses an ES module script (`<script type="module">`) and CDN dependencies, open it over a local HTTP server (or directly in a modern browser with internet access for CDN assets).

Using Python:
```bash
python -m http.server 8080
```
Then visit `http://localhost:8080` in your browser.

Using Node.js (`npx`):
```bash
npx serve .
```

---

## Project Structure

```text
.
├── index.html   # Complete single-file application (markup, styles, GLSL shaders, and JS modules)
└── README.md    # Project documentation
```
