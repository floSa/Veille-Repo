---
schema: 1
depot: mattdesl/gifenc
source_readme_sha: 8633fc850f83801c
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: surveiller
---

# mattdesl/gifenc

> Encodeur GIF en JavaScript pur, rapide, pour navigateur et Node.

## Le problème
Exporter une animation en GIF depuis le navigateur est lent avec les bibliothèques classiques.

## Ce que ça fait vraiment
Les pixels RGBA sont quantifiés en palette (port de PnnQuant), convertis en indices, compressés en LZW puis écrits dans un flux d'octets. 9 Ko avant gzip, ESM et CJS. Pas de dithering. Annonce 150 images 1024x1024 en environ 2,1 s avec des workers dans Chrome.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/index.js"] --> B["src/pnnquant2.js quantize"]
  A --> C["src/palettize.js applyPalette"]
  A --> D["src/lzwEncode.js"]
  D --> E["src/stream.js"]
  E --> F["src/constants.js"]
  G["test/encode_node.js"] --> A
```

## Essayer
```js
import { GIFEncoder, quantize, applyPalette } from 'https://unpkg.com/gifenc';
const palette = quantize(data, 256);
const index = applyPalette(data, palette);
const gif = GIFEncoder();
gif.writeFrame(index, width, height, { palette });
gif.finish();
```

## Coût et pièges
Gratuit. Pas d'API de workers intégrée : tu écris toi-même la répartition. Dernier push en septembre 2024.

## Ce que ce n'est pas
Pas un outil pour photos ni vidéos : sans dithering, il convient à des aplats vectoriels. Plus bas niveau que GIF.js.

## Alternatives
GIF.js, cité par le README : plus simple, mais plus de deux fois plus lent.

## Pour toi
À surveiller : pratique pour exporter des animations de visualisation depuis une page JS, mais peu actif depuis 2024.

