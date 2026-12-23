---
name: Pixel-Art Portrait and Scene Creation
description: Use when creating crisp 16-bit pixel-art portraits or social media scenes of real people from verified reference photos, using a 270x270 native grid, 64-colour quantisation, and 4x nearest-neighbour upscaling.
---

# Pixel-Art Portrait & Scene Creation

Use this workflow to create crisp, authentic 16-bit pixel-art scenes featuring real people (such as LinkedIn or social media visuals from meetings, talks, or events).

## 1. Gather and verify real reference photos
- Never invent a real person's face. Collect at least one clear, well-lit reference photo for every real person in the scene.
- Check local workspace references first (for example, portraits or event selfies), then fetch public profile photos (such as LinkedIn avatars) for guests.
- Visually inspect every reference photo before generating to confirm the person's identity, face clarity, hair, glasses, facial hair, and clothing cues.
- If a reference photo is low resolution (for example, a 200x200 avatar), upscale it cleanly (for example, 2x to 4x with Lanczos) into a working `refs/` folder so the image generator reads facial features accurately.
- If a verified reference photo cannot be obtained, stop and ask before generating.

## 2. Generate the base 16-bit illustration
- Generate the scene with `GenerateImage`, attaching all verified reference photos.
- Prompt specifics:
  - Describe each person's position (left/right), real likeness details from their reference photo (hair, glasses, facial hair, skin tone, outfit, expression, posture), and natural interaction.
  - Specify the setting, lighting, props, and mood (warm, cohesive colour palette, clean silhouettes).
  - Specify the target aspect ratio: default `1:1` square (`1080x1080`) or `4:5` portrait (`1080x1350`) for LinkedIn.
  - Include strict negative constraints: no baked-in text, no logos, no watermarks, no garbled signs, and blank notebooks or screens.
- Save the raw output (`gen1-raw.jpg`, `gen2-raw.jpg`, etc.) and visually inspect both the full frame and zoomed crops of each face and key props against the reference photos. Regenerate if likeness, framing, or artefacts are off.

## 3. True integer pixel-grid pass (Pillow)
Raw AI "pixel art" often has soft edges, uneven pixel sizes, and hundreds of thousands of colours. Lock it to a real pixel grid with Python and Pillow (`PIL`):
1. Crop or fit the chosen raw generation to the exact target aspect ratio.
2. Downscale to a clean native pixel grid that divides the final resolution by an exact integer:
   - For `1080x1080` square: `270x270` native grid (exact `4x` scale). Optional comparison tests: `216x216` (`5x`) or `256x256`.
   - For `1080x1350` (`4:5`): `216x270` native grid (exact `5x` scale).
   - Use `Image.Resampling.LANCZOS` (or `BOX`) for the downscale.
3. Quantise the native grid to a cohesive retro palette of **64 colours** using median-cut or adaptive quantisation with **no dithering** (`dither=Image.Dither.NONE`), then convert back to `RGB`. This removes muddy gradients while keeping facial features readable.
4. Upscale from the native grid back to the final delivery size (`1080x1080` or `1080x1350`) using **nearest-neighbour** (`Image.Resampling.NEAREST`) so every pixel block is razor-sharp with zero blur.
5. Save both:
   - The final crisp pixel-art PNG (for example, `<slug>-v1.png`, 64 unique colours, exact integer pixel blocks).
   - Optionally a smoother pre-pixelation alternate (`<slug>-v1-smooth-alt.png`) in case a softer look is preferred.

### Reference Python snippet
```python
from PIL import Image

raw = Image.open("gen-raw.jpg").convert("RGB")
# Downscale to native 270x270 grid (exact 4x divisor of 1080x1080)
native = raw.resize((270, 270), Image.Resampling.LANCZOS)
# Quantise to 64 colours with no dithering for crisp pixel clusters
quantised = native.quantize(colors=64, method=Image.Quantize.MEDIANCUT, dither=Image.Dither.NONE).convert("RGB")
quantised.save("native-270.png")
# Exact 4x integer nearest-neighbour upscale to 1080x1080
final = quantised.resize((1080, 1080), Image.Resampling.NEAREST)
final.save("scene-v1.png")
```

## 4. Visual quality check
- Inspect the final PNG at full size and zoomed crops of every face and any flat surfaces (notebooks, cups, background signs) alongside the original reference photos.
- Verify:
  - Both or all people genuinely resemble their reference photos.
  - Pixel edges are uniform and crisp (no blurry resampling or mixed pixel sizes).
  - Zero garbled text, logos, or watermarks.
  - Exact target dimensions and 64-colour palette.

## 5. Delivery
- Save the final PNG cleanly in a dedicated output folder alongside `refs/`.
- When the image is for a Notion Social Media OS post, attach the final PNG directly to the post row's `Assets` property before sending the post for review.
- Never publish or post externally without explicit approval.
