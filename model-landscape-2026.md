# Model landscape for photographic AI — June 2026

Dated snapshot. "Status" is judged for **photoreal fine-art print** work, not generic prompt-following. Verdicts are one practitioner's opinion.

## 1. Text-to-image base models

| Model | Type / date | Photoreal | Edit | License | Local? | Note for fine-art photo |
|---|---|---|---|---|---|---|
| FLUX.2 [dev] | 32B, 25/11/2025 | very high | yes (multi-ref) | non-commercial | local (FP8/GGUF) | strong workhorse; LoRA + ControlNet ecosystem |
| FLUX.2 [klein] 4B / 9B | distilled, 15/01/2026 | good | yes | 4B Apache, 9B non-comm | local | fast iteration; 4B is the commercially-free one |
| Qwen-Image-2512 (+ Edit-2511) | ~20B, 31/12/2025 | very high | yes | Apache-2.0 | local | best open realism+editing combo; commercial-safe |
| Z-Image / Turbo | 6B, base 28/01/2026 | very high (skin) | edit variant | Apache-2.0 | local | best realism-per-VRAM; great LoRA base |
| HiDream-O1-Image | 8B pixel-native, 08/05/2026 | very high | T2I+edit | MIT | local | "reasons before drawing"; tops open edit benchmarks |
| Krea 2 (Raw/Turbo) | 12B, weights 24/06/2026 | high, aesthetic-first | limited | custom community | local | film/mood-native look out of the box |
| Boogu-Image-0.1 | 10B, 16/06/2026 | high | yes (unified) | Apache-2.0 | local | very new; strong anatomy; `TextEncodeBooguEdit` |
| Ideogram 4.0 | 9.3B, 03/06/2026 | high | yes | non-commercial | local | bounding-box layout; "lens/aperture" prompt control |
| GPT Image 2 | reasoning, 21/04/2026 | top (blind votes) | yes | proprietary | subscription | best clean base, but "clean digital" signature; native res caps below 4K |
| Nano Banana Pro (Gemini 3 Pro Image) | 4K native, 20/11/2025 | top | yes | proprietary | subscription | best direct print resolution |
| Seedream 4.5 | 4K, Dec 2025 | very high, "filmic" | yes | proprietary | API only | excellent but cloud/paid |
| Imagen 4 (Ultra) | mid-2025 | high (eclipsed) | limited | proprietary | subscription | superseded by Nano Banana Pro |
| Reve 2.0 | layout-first 4K, 03/06/2026 | very high | yes | proprietary | API only | top compositional control |
| Recraft V4 | design-forward, Feb 2026 | high (design) | yes | proprietary | API | design/brand, not argentique |
| Midjourney v7 → v8.1 | v8.1 default 10/06/2026 | high but stylized | weak | proprietary | subscription | beautiful but low control |

**Takeaway.** For local fine-art: FLUX.2 [dev], Z-Image, Qwen-Image-2512, plus HiDream-O1 / Krea 2 / Boogu as fresh strong options. Frontier subscriptions = clean high-res base, then rebuild the film character locally.

## 2. Editing / inpaint / outpaint (integrating a real photo without losing micro-detail)

| Tool | Date | Type | Preserves real pixels? | Note |
|---|---|---|---|---|
| HiDream-O1-Image (edit) | 08/05/2026 | instruction | no (regenerates) | top open edit brain |
| Boogu-Image-0.1 | 16/06/2026 | instruction | no | newest, good anatomy |
| Qwen-Image-Edit-2511 | 23/12/2025 | instruction | no | well-documented value pick, Apache |
| FLUX.2 Kontext / Fill / Klein | Nov'25–Jan'26 | edit / inpaint / outpaint | no | Fill = inpaint+outpaint |
| Insert Anything | May 2025 | subject insertion | partial (identity-preserving) | dedicated to compositing a reference subject |
| LanPaint | 2026 | training-free inpaint | n/a (node) | works across most base models |
| ComfyUI-Inpaint-CropAndStitch | — | node (crop→sample→stitch) | **YES, outside-mask byte-exact** | the decisive node to keep real pixels |
| Differential Diffusion | core node | per-pixel denoise mask | seam-only | blends seams, denoise ~0.2–0.35 on the rim |

**Method that actually preserves a real photo:** no edit model keeps real pixels (they re-encode through a VAE). Composite the real element manually → **Crop-and-Stitch** (only the masked region is sampled) → **Differential Diffusion** on the seam → relight to match. The method preserves the pixels, not the model.

## 3. Upscale to print (~10k px, clean nocturnal blacks)

The real divide is **deterministic (regression/GAN)** vs **generative (diffusion)**. Generative invents grain/texture in flat dark areas.

| Tool | Date | Nature | Hallucinates blacks? | Verdict |
|---|---|---|---|---|
| 4xNomosWebPhoto_RealPLKSR | 28/05/2024 | GAN, deterministic | **no** | best base layer for print; clean blacks |
| TBG-ETUR | v1.2.11, 13/06/2026 | tiled refiner (per-tile denoise) | no (low denoise) | top refine; protect shadows tile-by-tile |
| DyPE | ICML 2026 | position extrapolation, 4K+ | mild | best detail; bridle in blacks |
| SeedVR2 v2.5 | Dec 2025 | one-step diffusion | **yes in flat/dark** | bridle hard; A/B only on textured regions |
| SUPIR | 2024 | diffusion | **yes (smudges)** | avoid on nocturnal flats |
| Topaz Gigapixel — High Fidelity 3 | 07-08/05/2026 | deterministic | no | strong offline finishing pass |
| Topaz — Redefine / Recover / Wonder | v8.0+ (2024-26) | generative | **yes** | avoid on dark areas |

**Practice:** deterministic base (4xNomos) → tiled refine (TBG-ETUR) with a **luminance-shadow mask** so denoise ≈ 0 in the blacks → grain LAST at full print resolution.

## 4. Relight

| Tool | Date | Local weights? | Verdict |
|---|---|---|---|
| Qwen-Image-Edit-2511 (native relight) | 23/12/2025 | yes (Apache) | main engine, prompt-controlled |
| IC-Light V1 (FBC) | 2024 | yes (SD1.5, low-res) | composite subject harmonization, finishing pass |
| DiffusionLight-Turbo | 2024/25 | yes | extracts a real HDRI light-probe from references |
| LBM Relighting | 2025 | yes (CC-BY-NC) | fast one-step appoint |
| IC-Light V2 | Oct 2024 | **no public local weights** | space/API only — not for a local pipeline |

## 5. Color / HDR / film-emulation (finishing)

| Tool | Repo / kind | Role |
|---|---|---|
| ComfyUI-Darkroom | jeremieLouvaert/ComfyUI-Darkroom | 161 stocks (real Capture One curves), per-channel H&D, physical halation, resolution-independent grain, print-stock chain |
| ComfyUI-Optical-Realism | skatardude10/ComfyUI-Optical-Realism | emulsion-curve grain, lens geometry, halation, DoF |
| Radiance (color science) | OCIO/ACES nodes | scene-linear working space, EXR/16-bit |
| Dehancer | plugin (DaVinci/Premiere/PS/Lr) | full photochemical emulation; reusable for stills AND video |
| DxO FilmPack 8 | app/plugin | lab-measured film curves + grain; photo only |

**Honest note on HDR / 16-bit:** a diffusion model outputs ~8-bit-equivalent. Working float/linear and exporting 16-bit TIFF/EXR avoids *destroying* tonal range (no banding under grading, clean highlight roll-off, physically-correct halation in linear) — but it does not *create* latitude. Real latitude comes from an HDR-trained route (e.g. a LogC-trained LoRA, or a frame from an HDR-capable video model) or from a real RAW base.
