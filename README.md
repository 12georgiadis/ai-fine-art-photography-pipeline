**English** · [Français](README.fr.md)

# AI Fine-Art Photography Pipeline — Field Notes (mid-2026)

Practitioner field notes on making **print-grade still images with AI** that read like real medium / large-format photography, using a **local-first ComfyUI pipeline** (open-weight models) plus frontier subscription models where they actually help.

Snapshot: **June 2026.** This field moves weekly — every model name and date here is "true as of then," not forever.

## Contents
- [`model-landscape-2026.md`](model-landscape-2026.md) — dated comparison of image / edit-inpaint-outpaint / upscale / relight / film-emulation models.
- [`pipeline-and-finishing.md`](pipeline-and-finishing.md) — the ordered production chain, the camera-emulation finishing layer, and the principles that matter.

## TL;DR — the five principles
1. **The model is secondary.** What makes an image read as a real photograph is the *chain*: resolution for the print, real bit depth, coherent optics/grain, and micro-coherence under magnification.
2. **Deterministic-first upscaling for clean blacks.** Generative upscalers (diffusion-based) hallucinate texture and "stars" in dark/flat zones — exactly where a night image must stay smooth.
3. **An 8-bit image relabeled 16-bit is not latitude.** Real tonal latitude comes from an HDR-trained generation route or from a real RAW base; the container alone adds nothing.
4. **Pick one coherent camera** (a film stock + a lens + an exposure) and make every finishing attribute agree with it. Incoherence (smartphone bokeh + perfect corners + heavy grain) is the #1 AI "tell."
5. **Trigger the aesthetic with dense dataset attractors** (film stock + format + photographer references) in the prompt; impose the *exact* camera physics (aperture, optics, grain calibration) in **finishing**, not in the prompt. Rare technical jargon a model never saw is noise.

## Why local-first
Open-weight models you run yourself give: no content-policy refusals on legitimate creative subjects, no metered cost, full control of the finishing chain, and reproducibility. Frontier subscription models are excellent for a clean high-res base or composition study, but they tend to a "clean editorial" signature and have content filters.

## Disclaimer
Independent field notes. No affiliation with any vendor. Model names and dates are from public sources as of mid-2026. **Respect each model's license** for your own use (several strong open models are non-commercial), and **disclose AI use** per the rules of any exhibition or competition — AI in art-photography prizes is still a contested, evolving question.

Text licensed **CC-BY-4.0**.

By [Ismaël Joffroy Chandoutis](https://ismaeljoffroychandoutis.com).
