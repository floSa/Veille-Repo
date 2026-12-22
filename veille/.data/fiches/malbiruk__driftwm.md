---
schema: 1
depot: malbiruk/driftwm
source_readme_sha: 195eb3c2c80ee828
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# malbiruk/driftwm

> **Compositeur** Wayland à canevas infini, où l'écran est une caméra, pour utilisateurs Linux.

## Le problème
Les gestionnaires de fenêtres empilent ou tassent les fenêtres dans des espaces de travail fixes.

## Ce que ça fait vraiment
Les fenêtres gardent leur taille sur un canevas 2D, avec déplacement et zoom au trackpad, souris, clavier ou tactile. Elles s'aimantent en groupes, la session se restaure et un IPC permet de le scripter.

## Comment c'est branché
```mermaid
flowchart TD
  BK["src/backend udev ou winit"] --> IN["src/input"]
  IN --> ACT["actions.rs"]
  CFG["src/config/toml.rs"] --> ACT
  ACT --> ST["state/mod.rs"]
  ST --> SN["layout/snap.rs"]
  ST --> R["src/render"]
  IPC["src/ipc"] --> ST
```

## Essayer
```bash
git clone https://github.com/malbiruk/driftwm.git
cd driftwm
make build
sudo make install
```

## Coût et pièges
Demande Rust 1.88 ou plus et des bibliothèques système. Logiciel expérimental, écrit en grande partie avec une IA selon l'auteur.

## Ce que ce n'est pas
Ni un bureau complet (barre, lanceur, notifications à ajouter) ni un gestionnaire en mosaïque ou à espaces de travail.

## Alternatives
niri : compositeur dont des détails d'implémentation sont repris.
vxwm : source d'inspiration.

## Pour toi
À ignorer pour le travail data : confort de bureau expérimental, sans effet sur les pipelines ou modèles.

