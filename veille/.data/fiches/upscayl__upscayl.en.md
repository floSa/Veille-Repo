# upscayl/upscayl

> **A desktop application that enlarges low-resolution images with AI models.**

## The problem
Enlarging a small image with a conventional tool makes it blurry or pixelated.
Using a super-resolution model by hand requires installation work.

## What it actually does
The user picks an image or a folder, a model and the output options.
The Electron interface launches an executable based on Real-ESRGAN and Vulkan, in single, batch or double-pass mode.
It tracks progress, compares before and after, copies metadata and accepts custom models.

## How it is wired
```mermaid
flowchart TD
  UI["renderer/pages/index.tsx"] --> PRE["preload.ts"]
  PRE --> MAIN["electron/index.ts"]
  MAIN --> ONE["image-upscayl.ts"]
  MAIN --> BATCH["batch-upscayl.ts"]
  ONE --> SP["spawn-upscayl.ts"]
  BATCH --> SP
```

## Trying it
```bash
brew install --cask upscayl
git clone https://github.com/upscayl/upscayl
npm install
npm run start
```

## Cost and gotchas
Free. A Vulkan-compatible graphics card is required; most integrated chips and CPUs are not suitable.

## What it is not
It corrects neither focus blur nor camera shake: the added details are guessed by the model.
Do not use it to restore faithful information.

## Alternatives
- upscayl-ncnn: the command-line tool, for automating batches.

## For you
Worth watching: handy for enlarging visuals or preparing images, but be careful on training or analysis data.
