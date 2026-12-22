---
schema: 1
depot: YuehaiTeam/cocogoat
source_readme_sha: d3cd3846e2e2d3d3
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# YuehaiTeam/cocogoat

> **Boîte à outils web** pour Genshin Impact : reconnaissance et gestion des succès, pour les joueurs.

## Le problème
Recenser à la main les succès obtenus est long.
Le jeu ne permet pas de les filtrer librement ni de les exporter.

## Ce que ça fait vraiment
L'OCR PaddleOCR sur onnxruntime tourne dans le navigateur pour lire les succès depuis des captures.
On les filtre par catégorie, tâche ou mission.
Un petit client Windows facultatif simule les clics.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.ts"] --> VIEW["src/views/AchievementScanner/"]
  VIEW --> WK["scanner.worker.ts"]
  WK --> OCR["src/modules/ocr.ts"]
  OCR --> ONNX["ppocr.onnx"]
  MAIN --> ST["src/store/index.ts"]
  ST --> OD["src/store/providers/onedrive/"]
```

## Essayer
```bash
pnpm serve
pnpm build
pnpm build:singlefile
```

## Coût et pièges
Gratuit. Le client de clics demande les droits administrateur, et la simulation d'entrées peut contrevenir aux règles du jeu. Le README est en chinois.

## Ce que ce n'est pas
Pas un outil officiel du jeu. Plusieurs fonctions sont encore en développement.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer côté travail, sauf comme exemple court d'OCR ONNX exécuté dans un navigateur si tu en as besoin.

