---
schema: 1
depot: blackboardsh/electrobun
source_readme_sha: cca5e484c9597522
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# blackboardsh/electrobun

> **Cadre pour créer et distribuer des applications de bureau en TypeScript.**

## Le problème
Les applications Electron produisent des paquets et des mises à jour volumineux.

## Ce que ça fait vraiment
Processus principal sur Bun, webview système ou Chromium embarqué en option, couche native Zig, C++ et Objective-C, RPC typé, mises à jour par patchs binaires. La CLI Hutch gère les outils.

## Comment c'est branché
```mermaid
flowchart TD
  H["hutch.config.ts"] --> B["package/build.ts"]
  B --> S["package/src"]
  S --> N["libNativeWrapper"]
  T["templates"] --> S
  K["kitchen/src"] --> S
```

## Essayer
```bash
bunx electrobun init
# ou
npx electrobun init
```

## Coût et pièges
Gratuit. Sous Linux, les utilisateurs finaux doivent avoir GTK 3 et WebKitGTK 4.1. L'installeur Hutch est un script distant exécuté directement.

## Ce que ce n'est pas
Pas compatible avec le code Electron tel quel. Cottontail est expérimental ; le rendu varie selon la webview système.

## Alternatives
Aucune nommée comme concurrente dans le README.

## Pour toi
À suivre pour empaqueter un outil IA local en TypeScript ; un écosystème encore jeune.

