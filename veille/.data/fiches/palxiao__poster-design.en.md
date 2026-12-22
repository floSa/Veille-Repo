# palxiao/poster-design

> Self-hostable **web poster editor** with administration and AI, for teams producing visuals.

## The problem
Producing posters or e-commerce images in series with a classic graphics tool is slow and hard to integrate.

## What it actually does
DOM editor in Vue 3 (text, images, SVG, QR, layers), PSD import, in-browser background removal via an ONNX model. Node server with SQLite, export with Puppeteer, image and text generation through an OpenAI-compatible API.

## How it is wired
```mermaid
flowchart TD
  V["src/views"] --> B["designBoard"]
  V --> S["src/store/design"]
  S --> API["src/api/index.ts"]
  API --> R["service/src/control/router.ts"]
  R --> SV["service/src/service"]
  SV --> DB["SQLite"]
  V --> CUT["packages/image-extraction"]
```

## Trying it
```bash
git clone https://github.com/palxiao/poster-design.git
cd poster-design
npm run prepared
npm run serve
```

## Cost and gotchas
Default administrator account `admin / 123456` to be changed. The AI needs a key (Zhipu by default); a paid Plus offering exists for companies.

## What it is not
Not a permissively licensed library: AGPL-3.0; the old MIT version lives on another branch. Documentation in Chinese.

## Alternatives
No alternative named in the README.

## For you
Watch: useful if you need to mass-generate visuals with an API, but the AGPL weighs on any integration.
