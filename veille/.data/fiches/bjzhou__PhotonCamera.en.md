# bjzhou/PhotonCamera

> **Open source Android camera** aiming for the look of a mirrorless camera, for mobile photographers.

## The problem
Third-party camera apps often produce over-sharpened images.

## What it actually does
Applies color recipes and LUTs, shoots bursts and does multi-frame stacking with super-resolution.
Simulates aperture blur with the midas-v2 depth model running locally.
Research scripts calibrate noise, color matrices and LUTs that are fed back into the application.

## How it is wired
```mermaid
flowchart TD
  A2["app/build.gradle.kts"] --> A1["app/src Camera2"]
  T1["calc_matrices.py"] --> A1
  T2["calibrate_dng_noise_model.py"] --> A1
  T3["tools/photon_denoise"] --> A1
  R2["scripts/research"] --> R1["research/phocus_glsl"]
  R1 --> R3["docs/research"]
  R3 --> A1
```

## Trying it
No command documented in the README.

## Cost and gotchas
Android 11 minimum. The blur is optimized for Qualcomm chips. The AI color simulation relies on Google Nano Banana 2, an external service whose terms are not documented.

## What it is not
Not a video app: the target is still photography. Background blur is still being refined. Quality gains are not measured in the README.

## Alternatives
None named in the README.

## For you
Watch it: the noise calibration and denoising are of interest to computer vision, to be read on the scripts side.
