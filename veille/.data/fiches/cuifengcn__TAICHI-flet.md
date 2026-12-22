---
schema: 1
depot: cuifengcn/TAICHI-flet
source_readme_sha: a661eb99d0920f43
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# cuifengcn/TAICHI-flet

> **Application Windows en chinois** réunissant médias, lectures en ligne, petits outils et fonctions d'IA.

## Le problème
Fonds d'écran, musique, romans, vidéos et recherches de partages sont dispersés sur de nombreux sites.
L'application les regroupe dans une seule interface de bureau.

## Ce que ça fait vraiment
Interface Flet : `ui.py` monte les écrans de `views`, chacun appelant un module de `methods` pour récupérer images, musiques ou romans.
Ajoute conversation, génération d'images et de vidéos par modèles tiers, et automatisation Windows par langage naturel.
Outils annexes : PDF vers Word, OCR, TTS, détourage.
Le README indique que le code source n'est plus synchronisé ; seuls les installateurs sont mis à jour.

## Comment c'est branché
```mermaid
flowchart TD
  UI["ui.py"] --> MAIN["views/main.py"]
  MAIN --> MOUNT["views/mountain.py"]
  MAIN --> RAIN["views/rain.py"]
  MAIN --> IMM["views/immortality.py"]
  MOUNT --> IMG["methods/getimages.py"]
  RAIN --> MUS["methods/getmusics.py"]
  IMM --> BOOK["methods/getbooks.py"]
```

## Essayer
Aucune commande documentée. L'installateur Windows se télécharge sur le site moshangwangluo.com.

## Coût et pièges
Connexion obligatoire pour l'IA, facturée en points ; un abonnement VIP débloque sources et outils (3 appareils au plus).
Le binaire distribué n'est plus vérifiable à partir du dépôt.

## Ce que ce n'est pas
Ce n'est plus un projet open source à jour, malgré la licence MIT affichée.
La légalité des contenus agrégés (musique, romans, films) n'est pas documentée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : binaire opaque et agrégation de contenus, sans rien de réutilisable pour du travail data ou IA.

