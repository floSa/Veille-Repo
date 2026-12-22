---
schema: 1
depot: asadahimeka/pixiv-viewer
source_readme_sha: 060f2c14ad88d18f
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, compte à créer, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# asadahimeka/pixiv-viewer

> **Visionneuse** web tierce de Pixiv, pour consulter illustrations, mangas et romans.

## Le problème
Parcourir et télécharger des oeuvres Pixiv avec plus d'options que l'interface d'origine.

## Ce que ça fait vraiment
Application Vue 2 et PWA : recherche, classements, téléchargements multiformats, lecture de romans.
Traduction de manga avec détection, OCR et retouche locales via ONNX, traduction par LLM tiers.
Plusieurs API et miroirs d'images configurables.

## Comment c'est branché
```mermaid
flowchart TD
  VIEWS["src/views"] --> API["src/api"]
  API --> DB["localDb.js"]
  VIEWS --> SHI["shinobu/index.js"]
  SHI --> PIPE["pipeline detect ocr inpaint"]
  PIPE --> ONNX["onnx-worker.js"]
```

## Essayer
```bash
pnpm install
pnpm serve
pnpm build
```

## Coût et pièges
Auto-héberger exige une API (HibiAPI ou pxve-api) et un proxy d'images. La traduction passe par un fournisseur LLM. Usage commercial exclu selon l'avertissement.

## Ce que ce n'est pas
Pas un produit officiel Pixiv.
Les droits des oeuvres restent à leurs auteurs.

## Alternatives
- journey-ad/pixiv-viewer : le projet d'origine.

## Pour toi
À ignorer comme application ; la chaîne ONNX dans le navigateur est le seul point à consulter si tu fais de l'inférence côté client.

