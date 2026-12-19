# mattdesl/gifenc

> Fast, pure JavaScript GIF encoder, for browser and Node.

## The problem
Exporting an animation as GIF from the browser is slow with conventional libraries.

## What it actually does
RGBA pixels are quantized into a palette (a port of PnnQuant), converted to indices, LZW-compressed and then written to a byte stream. 9 KB before gzip, ESM and CJS. No dithering. Claims 150 frames of 1024x1024 in about 2.1 s with workers in Chrome.

## How it is wired
```mermaid
flowchart TD
  A["src/index.js"] --> B["src/pnnquant2.js quantize"]
  A --> C["src/palettize.js applyPalette"]
  A --> D["src/lzwEncode.js"]
  D --> E["src/stream.js"]
  E --> F["src/constants.js"]
  G["test/encode_node.js"] --> A
```

## Trying it
```js
import { GIFEncoder, quantize, applyPalette } from 'https://unpkg.com/gifenc';
const palette = quantize(data, 256);
const index = applyPalette(data, palette);
const gif = GIFEncoder();
gif.writeFrame(index, width, height, { palette });
gif.finish();
```

## Cost and gotchas
Free. No built-in workers API: you write the work distribution yourself. Last push in September 2024.

## What it is not
Not a tool for photos or videos: without dithering, it suits flat vector graphics. Lower-level than GIF.js.

## Alternatives
GIF.js, cited by the README: simpler, but more than twice as slow.

## For you
Watch: handy for exporting visualization animations from a JS page, but little activity since 2024.
