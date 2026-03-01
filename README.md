# Comfyui-SynthidBypass

Custom node: **Synthid-Bypass-Facedetailer**

Purpose: A model-swap face detailer built on Impact Pack SEGS detail flow, with direct `MODEL/CLIP/VAE/POSITIVE/NEGATIVE` inputs and adaptive denoise controls.

## Inputs (core)
- `image` (IMAGE): source image to detail
- `segs` (SEGS): detected regions (usually from `MaskToSEGS`)
- `model` (MODEL): from your diffusion model loader / patched model path
- `clip` (CLIP)
- `vae` (VAE)
- `positive` / `negative` (CONDITIONING)
- standard sampling/detail controls (`steps`, `cfg`, `sampler_name`, `scheduler`, etc.)

## Adaptive denoise (simplified)
- `adaptive_mode`: `largest_face` or `per_face`
- `adaptive_ratio`: face-ratio target for base denoise
- `adaptive_denoise_min`, `adaptive_denoise_max`: clamp range

Formula:
`applied_denoise = clamp(base_denoise * (face_ratio / adaptive_ratio), min, max)`

## Outputs
- `segs` (SEGS): enhanced segments
- `cnet_images` (IMAGE list): control previews
- `denoise_values` (FLOAT list): denoise used per segment
- `denoise_report` (STRING): detailed per-segment denoise log

## Typical usage
1. Detect faces -> `MaskToSEGS`
2. `Synthid-Bypass-Facedetailer`
3. `SEGSPaste` back onto target canvas

## Dependencies
- Requires `ComfyUI-Impact-Pack` to be installed and enabled.
