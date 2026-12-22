---
schema: 1
depot: karakeep-app/karakeep
source_readme_sha: 68e769d2d94115a9
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: adopter
---

# karakeep-app/karakeep

> **Gestionnaire** auto-hébergé de marque-pages, notes, images et PDF avec étiquetage par IA.

## Le problème
Les liens accumulés se perdent, sans aperçu ni recherche, et les services tiers ferment.

## Ce que ça fait vraiment
Enregistre liens, notes, images et PDF avec titres et aperçus récupérés.
Recherche plein texte et sémantique, OCR, résumés et étiquettes par LLM, y compris locaux via Ollama.
Archive pages et vidéos, importe flux RSS et autres services.
Extensions navigateur, applications mobiles, API REST et CLI.

## Comment c'est branché
```mermaid
flowchart TD
  W["apps/web"] --> T["packages/trpc"]
  M["apps/mobile"] --> T
  E["browser-extension"] --> T
  T --> D["packages/db"]
  K["apps/workers"] --> D
  K --> P["packages/plugins"]
```

## Essayer
Aucune commande documentée dans le README : voir la documentation d'installation, ou la démo en lecture seule.

## Coût et pièges
Auto-hébergé gratuit ; offre cloud payante. Meilisearch et un navigateur d'exploration en plus.
Les appels OpenAI sont à ta charge, sauf Ollama. 735 issues ouvertes.

## Ce que ce n'est pas
Pas une base vectorielle ni un système de RAG.
La gestion serveur et les sauvegardes restent à toi.

## Alternatives
- Linkwarden : axé sur les liens et les collections partagées.
- memos : notes rapides, sans archivage des liens.
- Wallabag : lecture différée établie.

## Pour toi
Bon choix pour centraliser ta veille technique avec étiquetage par modèle local, sans dépendre d'un service tiers.

