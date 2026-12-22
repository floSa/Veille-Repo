---
schema: 1
depot: remorses/gpuix
source_readme_sha: 054ed1c89682a516
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# remorses/gpuix

> **Interfaces React ou Solid rendues par GPUI, le moteur GPU de Zed, sans web view.**

## Le problème
Electron embarque un navigateur entier pour une interface de bureau.
Les moteurs natifs rapides imposent de quitter TypeScript.

## Ce que ça fait vraiment
Des reconcilers React et Solid envoient des lots de mutations à un addon Rust.
Celui-ci tient un arbre d'éléments peint via Metal, DirectX, Vulkan ou WebGPU dans le navigateur.
Binaire autonome avec Bun, mise à jour depuis les releases GitHub, rechargement à chaud.

## Comment c'est branché
```mermaid
flowchart TD
  ex["example-app/app.tsx"] --> rc["react/reconciler/host-config.ts"]
  sd["solid/src/renderer.ts"] --> hr["host-runtime.ts"]
  rc --> hr
  hr --> lib["native/src/lib.rs"]
  lib --> et["element_tree.rs"]
  et --> rend["renderer.rs : GPUI"]
```

## Essayer
```bash
bunx @gpuix/cli new my-app
cd my-app
bun run dev
```

## Coût et pièges
Gratuit ; version avant 1.0, adaptateur et `@gpuix/native` à figer sur la même version exacte.
Un texte sans `color` s'affiche en noir ; pas de retour arrière de mise à jour sous Windows.

## Ce que ce n'est pas
Ce n'est pas du DOM : le CSS et les bibliothèques web ne s'appliquent pas tels quels.
Ce n'est pas stable : des ruptures sont annoncées avant la v1.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pratique pour une application de bureau autour d'un agent (Markdown, diff, code natifs), mais trop jeune pour un livrable.

