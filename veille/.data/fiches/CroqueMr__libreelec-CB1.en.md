# CroqueMr/libreelec-CB1

> LibreELEC x86 build with high-precision Dolby Vision in Kodi, for home cinema.

## The problem
Kodi on PC does not faithfully reconstruct Dolby Vision, notably FEL, nor on HDR10 displays.

## What it actually does
A LibreELEC x86 image that plays Dolby Vision (profiles 5, 7 MEL/FEL, 8.x, 10), HDR10, HDR10+, HLG and SDR, with conversions between formats, Blu-ray menus, 3D Blu-ray and CB1 NScale neural upscaling. CB1 Studio, in the browser, tunes the tone mapping profiles. It needs a native HDMI output on an Intel, AMD or NVIDIA GPU (experimental).

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["Source vidéo"] --> B["Kodi + circuits CB1"]
  B --> C["GPU (HDMI natif)"]
  C --> D["TV ou projecteur"]
  E["CB1 Studio (navigateur)"] --> B
  F["CB1 NScale"] --> B
```

## Trying it
No documented command: image to download from the Releases, installation described in the linked documentation.

## Cost and gotchas
Free. Minimum hardware cited: Ryzen 5 3500U or Intel N100. HDMI must come out of the GPU (no DisplayPort or USB-C to HDMI). The NScale bundle is under a separate license and absent from the source repository. No license declared.

## What it is not
Not an official LibreELEC or Dolby project. Not a data tool. NVIDIA is marked experimental and not recommended.

## Alternatives
No alternative named in the README (it compares its output to that of AM6B+ and Dune players).

## For you
Ignore: video playback tool unrelated to your profile, and with no declared license.
