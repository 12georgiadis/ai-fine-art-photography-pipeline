# The pipeline + the camera-emulation finishing layer

Two entry points, one shared finishing chain. The guiding idea: in a traditional photo pipeline fidelity flows downhill from the camera to delivery; with AI you start from a low-bit, low-res signal and must **rebuild fidelity after generation, step by step**.

## Entry A — 100% generative (text-to-image)
Engine: **ComfyUI**. Friendly front-ends over the same backend: **SwarmUI** (form UI + the node graph + a Grid to compare models), **InvokeAI** (canvas inpaint/outpaint), **Krita AI Diffusion** (paint + AI in Krita).

```
generate base (depth/structure-conditioned) → relight → inpaint/composite
  → deband (structure-preserving, before widening bit depth)
  → upscale, DETERMINISTIC, to print res (≈10k px)
  → move to 16-bit / EXR, widen working space (ACEScg / ProPhoto)
  → composite/retouch in 16–32 bit (Photoshop / Krita / Nuke)
  → grade + ICC soft-proof
  → grain + halation + optics LAST, at full resolution
  → export 16-bit TIFF for the print
```

## Entry B — editing a real RAW capture (the most certain route to true MF quality)
RAW developer first (Capture One for medium-format/digital backs + soft-proof; darktable 5.6 free, 16-bit, AI denoise/debayer; or `rawpy`/`jedypod/debayer` → scene-linear EXR). Develop to a **16-bit ProPhoto / linear master** and never touch it again.

```
develop RAW → 16-bit master (kept intact)
  → AI edits a low-dynamic PROXY of one region only
  → reinject as a DELTA via frequency separation
     (keep the sensor's detail/grain from the RAW, borrow only light/color from the AI;
      reconstruct clipped highlights from the linear master)
  → 32-bit comp (Nuke / DaVinci Fusion / a 32-bit ComfyUI comp)
  → grade + soft-proof → grain → 16-bit TIFF
```
**Never push the whole RAW through the model** (its latent is display-referred ≈ 8-bit). Edit a proxy, reinject as a delta. Note: some host apps' generative-fill tools do not run in 32-bit — use them to *reinject*, not to inpaint.

## Where 16-bit is maintained
The master stays 16-bit/float end to end. The only place it drops to 8-bit is inside the model's latent (unavoidable) — which is exactly why you edit a proxy and reinject as a delta. **Deband before widening to 16-bit** (otherwise the generator's banding shows in the print's gradients).

---

# The camera-emulation finishing layer

This is where an image flips from "AI render" to "photograph." The #1 tell is **physical incoherence** (a 35 mm f/1.4 bokeh on a deep-focus scene, perfect corners, grain that doesn't match resolution).

## Golden rule: one camera, decided up front
Either **medium-format digital** (huge dynamic range, clean, fine structured noise, precise color science) or **film** (grain, halation, H&D roll-off). Never both. Then every attribute below agrees with that one choice.

## Attribute by attribute (what + tool)
- **Depth of field / aperture.** Don't let the model fake it. Generate deep-focus, then add a **depth-map-driven** blur (physically correct, not gaussian). Medium-format reads as f/5.6–f/11 with a gentle transition, not a creamy 35 mm bokeh.
- **Focal length / perspective.** Decided at generation (field of view). Barely fixable later — frame it right.
- **Optics: vignetting, chromatic aberration, corner softness.** AI is too perfect corner-to-corner. Add subtle vignette + edge CA + slight corner softness (Optical-Realism / Camera-Raw lens effects).
- **Halation / bloom.** Light bleeding around bright sources, in **linear**. A tungsten-film look gives a red halo on the sources.
- **Dynamic range / roll-off.** The film H&D curve (soft highlight shoulder, shadow toe) or the sensor response. In **16-bit** for a smooth roll-off without banding.
- **ISO noise vs film grain (don't conflate).** Digital = fine luminance noise (low ISO ≈ minimal). Film = clumped silver-halide grain, size scales with ISO. **Calibrate grain to the print size** (correct size in mm at 300 dpi) and apply it **last**, full resolution. A real scanned grain plate beats procedural grain.
- **Color science.** The stock/sensor "fingerprint" (e.g. warm skins + green separation of a portrait negative). Calibrated film profiles, not a generic LUT.

## Order of the finishing layer (after upscale, in 16-bit)
```
1. tonal response / H&D curve (dynamic range, roll-off)
2. color science (stock / sensor)
3. optics: depth-aware DoF → vignette → CA → corner softness → halation
4. noise/grain (ISO-appropriate, print-calibrated) — LAST
5. final pass: subtle diffusion/glow (pro-mist), output sharpening → 16-bit TIFF
```

## Two cross-cutting principles
- **Dataset density beats free choice.** A generator reproduces what is *dense* in its training data. "Medium-format film", a film stock name, and a photographer's name are dense, reliable attractors; an obscure specific camera body is sparse and yields a generic "pro photo" mush. (Same reason "shot on a popular cinema camera" triggers reliably while an obscure niche capture format does not.) So: trigger the look with dense attractors in the prompt; impose the exact camera physics in finishing.
- **Micro-coherence audit at 100%.** At a one-metre print the tell is not grain, it's micro-incoherence under magnification — anatomy, repeated foliage, reflections, optical consistency across composited elements. A full 100% artefact pass is mandatory.
