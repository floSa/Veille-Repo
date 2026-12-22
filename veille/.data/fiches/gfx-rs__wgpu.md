---
schema: 1
depot: gfx-rs/wgpu
source_readme_sha: 4becc4e1285492ae
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# gfx-rs/wgpu

> **API graphique et de calcul** en Rust, fondée sur WebGPU, pour développeurs de moteurs.

## Le problème
Cibler Vulkan, Metal, D3D12, OpenGL et le web oblige à écrire plusieurs backends.

## Ce que ça fait vraiment
Expose une API unique, sûre, exécutée nativement ou en WebAssembly. Naga traduit les shaders WGSL vers la plateforme. Elle est au cœur de WebGPU dans Firefox, Servo et Deno.

## Comment c'est branché
```mermaid
flowchart TD
  A["wgpu"] --> C["wgpu-core"]
  N["naga"] --> C
  TY["wgpu-types"] --> C
  C --> H["wgpu-hal"]
  H --> V["Vulkan"]
  H --> M["Metal"]
  H --> D["DX12"]
  H --> G["OpenGL"]
```

## Essayer
```bash
cargo run --bin wgpu-examples
```

## Coût et pièges
Gratuit sous Apache-2.0. Rust 1.87 minimum (1.95 pour les tests) ; une version cassante sort tous les trois mois et les spécifications restent en brouillon.

## Ce que ce n'est pas
Pas un moteur de jeu ni un remplaçant de CUDA pour l'entraînement de modèles.

## Alternatives
- wgpu-native : liaisons C pour d'autres langages.

## Pour toi
À surveiller comme voie de calcul GPU portable vers le navigateur, sans l'adopter pour tes entraînements.

