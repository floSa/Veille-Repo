# leejet/sdcpp-webui

> Lightweight Vue web interface for driving a stable-diffusion.cpp server, for image and video generation.

## The problem
The `stable-diffusion.cpp` server exposes a native API with no convenient interface for setting prompts, LoRAs, sizes and reference inputs.

## What it actually does
The interface calls the `sdcpp` API (capabilities, img_gen, vid_gen, jobs) and picks image or video depending on the recipe. It handles negative prompt, sampler, LoRAs, init images, masks, controls and job preview with cancellation. An optional "Enhance" goes through an OpenAI-compatible API. It builds into a single `index.html`, which can be embedded in `sd-server`.

## How it is wired
```mermaid
flowchart LR
  A[App.vue] --> B[src/lib API et mapping]
  B --> C[/sdcpp/v1/img_gen et vid_gen/]
  C --> D[Serveur stable-diffusion.cpp]
  B --> E[Jobs: polling et annulation]
  A --> F[API compatible OpenAI: Enhance]
```

## Trying it
```bash
pnpm install
pnpm dev
pnpm build
pnpm build:header
pnpm type-check
```

## Cost and gotchas
Free. It requires Node 20+, pnpm 10+ and a `stable-diffusion.cpp` server with the `sdcpp` API enabled, so in practice a GPU to generate (not specified). Settings, API key included, are stored in the browser's localStorage; CORS must be handled.

## What it is not
It is not a generation engine: without a backend server, it does nothing. It does not use the OpenAI-compatible or A1111 routes to generate.

## Alternatives
No alternative named in the README.

## For you
Adopt if you run `stable-diffusion.cpp` locally: a thin interface, aligned with the native API, that saves you from writing calls by hand.
