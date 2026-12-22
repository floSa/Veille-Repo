---
schema: 1
depot: steipete/summarize
source_readme_sha: 70a95750a09f085e
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: adopter
---

# steipete/summarize

> **Outil qui extrait et résume** pages, fichiers, vidéos et podcasts, en terminal ou navigateur.

## Le problème
Récupérer le texte propre d'une page ou d'une vidéo avant de le résumer demande plusieurs outils bricolés.

## Ce que ça fait vraiment
Extrait le contenu (Readability, sous-titres, transcription locale ou distante), avec sortie JSON.
Résume via des API, Ollama, OpenRouter ou des CLI de code authentifiés.
Capture des diapositives de vidéos avec OCR optionnel.
Extensions Chrome et Firefox ; bibliothèque `@steipete/summarize-core`.

## Comment c'est branché
```mermaid
flowchart TD
  RUN["src/run"] --> APP["src/application"]
  EXT["apps/chrome-extension"] --> DMN["src/daemon"]
  DMN --> APP
  APP --> CORE["packages/core"]
  APP --> LLM["src/llm"]
  APP --> CACHE["cache-database.ts"]
```

## Essayer
```bash
npx -y @steipete/summarize --version
npm install --global @steipete/summarize
summarize "https://example.com" --extract --plain
summarize "https://example.com" --cli codex
```

## Coût et pièges
Gratuit (MIT) ; l'extraction marche sans clé, le résumé consomme ton API ou ton abonnement. Node 24 minimum via npm ; `ffmpeg`, `yt-dlp` et `tesseract` optionnels.

## Ce que ce n'est pas
Ce n'est pas un modèle : la qualité du résumé dépend du fournisseur choisi.
Projet créé fin 2025, porté par une personne.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Adopter pour la veille : extraction propre en une commande, réutilisable en pipeline grâce au JSON.

