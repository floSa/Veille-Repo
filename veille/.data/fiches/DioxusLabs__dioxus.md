---
schema: 1
depot: DioxusLabs/dioxus
source_readme_sha: f8a4dc1f1005495e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# DioxusLabs/dioxus

> **Framework Rust** pour des applications web, bureau et mobiles depuis un seul code.

## Le problème
Couvrir plusieurs plateformes en Rust demande d'assembler rendu, état et empaquetage.

## Ce que ça fait vraiment
Interface déclarative avec la macro `rsx!` et un état par signaux.
Rendus web, webview, serveur, liveview et un rendu WGPU expérimental.
Fonctions serveur appuyées sur axum.
La CLI `dx` sert, recharge à chaud et empaquette.

## Comment c'est branché
```mermaid
flowchart TD
  RSX["packages/rsx"] --> C["packages/core"]
  S["signals"] --> C
  C --> W["packages/web"]
  C --> D["packages/desktop"]
  C --> SSR["packages/ssr"]
  CLI["packages/cli"] --> W
```

## Essayer
```bash
curl -fsSL https://dioxuslabs.com/install.sh | bash
cargo run --example <example>
dx serve --example <example> --platform web -- --no-default-features
```

## Coût et pièges
Rust requis. La branche main vise la version git ; les exemples pour la version stable sont sur la branche 0.6.

## Ce que ce n'est pas
Pas un outil de tableaux de bord data. Le rechargement à chaud du code Rust et le rendu natif sont expérimentaux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : un pari front en Rust, sans retour pour des pipelines et des modèles.

