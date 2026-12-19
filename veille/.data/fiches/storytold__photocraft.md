---
schema: 1
depot: storytold/photocraft
source_readme_sha: b1e6ed04b3b3fbe3
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# storytold/photocraft

> Éditeur d'images à calques façon Photoshop, écrit en Rust, pour qui veut une alternative libre et pilotable par agent.

## Le problème
Photoshop est payant et fermé ; ses fichiers PSD sont difficiles à manipuler hors de l'outil Adobe, et il est peu scriptable.

## Ce que ça fait vraiment
Éditeur natif avec calques, masques, calques de réglage, styles, texte, vecteurs, pinceaux, lecture et écriture de PSD. Le rendu passe par un compositeur GPU (wgpu) avec un compositeur CPU de référence. Toutes les actions sont des commandes d'un même registre (500+), appelables depuis l'interface, la CLI, un canal de contrôle JSON ou un serveur MCP. Le README se déclare en alpha.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  UI["Interface egui"] --> CMD["Registre de commandes 500+"]
  CLI["photocraft-cli"] --> CMD
  MCP["Serveur MCP"] --> CMD
  CTRL["Canal de contrôle JSON"] --> CMD
  CMD --> DOC["Modèle de document"]
  DOC --> GPU["Compositeur wgpu"]
  DOC --> PSD["Crate PSD"]
```

## Essayer
```bash
git clone https://github.com/storytold/photocraft
cd photocraft
cargo run --release -p photocraft -- image.psd
photocraft-cli mcp
```

## Coût et pièges
Gratuit, hors ligne, sans compte. Les installateurs sont sur les releases GitHub ; compiler demande Rust (non listé dans les prérequis standard). Pas de glisser-déposer sous Wayland natif.

## Ce que ce n'est pas
Pas un remplaçant de Photoshop pour le travail pro quotidien, selon le README lui-même : pas de fonctions IA/génératives, typographie et plug-ins limités. « Câblé » ne veut pas dire « équivalent en comportement ».

## Alternatives
Aucune alternative nommée dans le README hors Photoshop (la cible) ; voir les autres Crafting Apps (VectorCraft, LightCraft) pour d'autres usages.

## Pour toi
Surveiller : utile si tu veux piloter un éditeur d'images par MCP ou CLI, mais encore alpha et hors cœur data/IA.

