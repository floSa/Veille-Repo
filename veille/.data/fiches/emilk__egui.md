---
schema: 1
depot: emilk/egui
source_readme_sha: f6d9742a2cc9d537
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# emilk/egui

> **Bibliothèque** d'interface graphique en mode immédiat pour Rust, sur le web et en natif.

## Le problème
Les interfaces à état conservé imposent des rappels et une synchronisation entre état applicatif et affichage.

## Ce que ça fait vraiment
Le code décrit l'interface à chaque image : boutons, curseurs, fenêtres, mise en page, texte.
`eframe` fournit le cadre pour le web, Linux, Mac, Windows et Android ; `egui` s'intègre à un moteur existant.
Le dessin passe par des maillages triangulaires rendus par glow ou wgpu.
L'accessibilité s'appuie sur AccessKit.

## Comment c'est branché
```mermaid
flowchart TD
  F["eframe"] --> E["egui"]
  E --> P["epaint"]
  E --> M["emath"]
  E --> C["ecolor"]
  F --> G["egui_glow"]
  F --> W["egui-wgpu"]
  F --> I["egui-winit"]
```

## Essayer
```bash
cargo run --release -p egui_demo_app
```
Sous Linux, le README demande d'abord d'installer des paquets de développement.

## Coût et pièges
Gratuit, MIT ou Apache-2.0. Nécessite Rust (hors liste des prérequis).
Les nouvelles versions cassent l'API ; une très grande zone défilante coûte du processeur.

## Ce que ce n'est pas
Pas une interface d'aspect natif ni un cadre applicatif.
La mise en page est plus difficile qu'en mode conservé. 1 171 issues ouvertes.

## Alternatives
- Dear ImGui : même principe pour C++, avec de nombreux backends.

## Pour toi
À retenir si tu construis un visualiseur temps réel en Rust (Rerun l'utilise) ; en Python, Streamlit ou équivalent reste plus direct.

