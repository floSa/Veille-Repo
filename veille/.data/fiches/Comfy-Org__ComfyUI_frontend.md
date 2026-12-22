---
schema: 1
depot: Comfy-Org/ComfyUI_frontend
source_readme_sha: afd95fd0ab1edbb7
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# Comfy-Org/ComfyUI_frontend

> **Interface** web officielle de ComfyUI, l'éditeur de graphes pour la génération d'images.

## Le problème
Assembler un pipeline de diffusion demande un éditeur de nœuds utilisable et extensible.

## Ce que ça fait vraiment
Fournit l'interface en Vue : graphe, barres latérales, recherche de nœuds, raccourcis, traduction en 14 langues.
Expose une API d'extensions : commandes, menus, onglets, réglages, notifications.
Publie une version mineure après deux semaines de développement et deux de gel, plus des versions nocturnes.

## Comment c'est branché
```mermaid
flowchart TD
  AV["src/App.vue"] --> WB["src/workbench"]
  WB --> RD["src/renderer"]
  WB --> CP["src/components"]
  CP --> PL["src/platform"]
  CP --> DS["packages/design-system"]
  BT["browser_tests"] --> AV
```

## Essayer
Argument à ajouter au lancement de ComfyUI pour la version nocturne :
```bash
--front-end-version Comfy-Org/ComfyUI_frontend@latest
```

## Coût et pièges
Gratuit. Il faut un ComfyUI, dont le GPU n'est pas traité ici.
Des API d'extension ont été dépréciées ou supprimées (toasts en v1.58) : vérifier ses extensions.

## Ce que ce n'est pas
Pas le moteur de génération, qui reste ComfyUI.
La version nocturne n'est pas stabilisée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu industrialises des workflows ComfyUI : les ruptures d'API d'extension ont un effet direct.

