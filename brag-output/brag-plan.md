# FinSight Agent — `/brag-slim` Launch Video Plan

- **Angle:** Why accuracy fails on imbalanced fraud (~2%), and how FinSight Agent solves it with honest 5-fold temporal PR-AUC benchmarking, TreeSHAP explainability, and a zero-credential offline-capable agent.
- **Format:** Landscape 1920×1080, 30fps, 18.0s (540 frames)
- **Tone:** `default` — punchy, crisp, technical-modern
- **Tempo:** 120 BPM (1 beat = 0.5s = 15 frames)
- **Visual Identity (from `app/common.py`):**
  - Background: `#0B1120`
  - Surface: `#111827` / `#1E293B`
  - Accent (Emerald): `#34D399`
  - Warning (Amber): `#F59E0B`
  - Danger (Red): `#EF4444`
  - Muted: `#8A97B0`
  - Text: `#F8FAFC`

## Storyboard (18.0s total)

1. **Hook (0.0–3.0s, frames 0–89):**
   `~2% fraud hides in 98% noise.` → `Accuracy lies.`
2. **Reveal (3.0–6.0s, frames 90–179):** *(Poster frame pulled from ~4.8s)*
   `FinSight Agent` wordmark + `"Autonomous personal finance analyst."` + real pills from `app/Home.py`.
3. **Highlight 1 — Model Benchmark (6.0–10.5s, frames 180–314):**
   Animated 5-fold temporal CV PR-AUC bar chart for all 6 models (exact numbers from `README.md`), spotlighting LightGBM (`PR-AUC 0.828`, `F1 0.733`, native TreeSHAP).
4. **Highlight 2 — TreeSHAP & Grounded Agent (10.5–14.5s, frames 315–434):**
   Placeholder flagged transaction (`tx_8842 · $2,480.00 · Foreign Wire`, obviously fictional) with TreeSHAP attribution bars and grounded Q&A card.
5. **Outro / CTA (14.5–18.0s, frames 435–539):**
   Terminal quickstart (`git clone` + `streamlit run app/Home.py`) + repo metadata.

## Audio
Synthesized 120 BPM track in D minor (kick, soft hats, bass, muted synth pluck, subtle transition chimes on cuts at 3.0s, 6.0s, 10.5s, 14.5s), rendered to `work/audio.wav` and muxed with `ffmpeg`.
