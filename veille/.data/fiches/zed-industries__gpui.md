---
schema: 1
depot: zed-industries/gpui
source_readme_sha: bed79349f1056fe9
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# zed-industries/gpui

> Framework d'interface graphique Rust accéléré par GPU, issu de l'éditeur Zed, pour développeurs d'applications natives.

## Le problème
Construire une interface native rapide et multiplateforme en Rust sans passer par un navigateur embarqué.

## Ce que ça fait vraiment
Dessine directement via Metal, DirectX 11, wgpu ou WebAssembly, à 120 images par seconde annoncées. La mise en page suit le flexbox, avec un style écrit en appels de méthode proches de Tailwind. Les vues se reconstruisent depuis un état Rust, sans DOM virtuel : on appelle `cx.notify()`.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["Application Rust"] --> B["gpui (vues, éléments)"]
  B --> C["gpui_platform"]
  C --> D["Metal / DirectX 11 / wgpu"]
  C --> E["WebAssembly"]
```

## Essayer
```bash
cargo new my-app
cd my-app
cargo add gpui gpui_platform --features gpui_platform/font-kit,gpui_platform/wayland,gpui_platform/x11
cargo run
```

## Coût et pièges
Gratuit. Il faut Rust stable à jour (aucun MSRV garanti) et les dépendances système. Les versions avant 1.0 peuvent casser l'API. Le build web multithread demande Rust nightly. Licence présente mais non identifiée par GitHub.

## Ce que ce n'est pas
Pas stable : pré-1.0, il évolue avec Zed. Pas un outil de visualisation de données.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un framework d'interface Rust instable n'apporte rien à un travail data, IA ou MLOps.

