---
schema: 1
depot: SillyTavern/SillyTavern-Docs
source_readme_sha: 61fb86de39b266f2
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# SillyTavern/SillyTavern-Docs

> **Documentation de SillyTavern, interface locale de discussion avec des modèles de langage.**

## Le problème
SillyTavern offre beaucoup de réglages, avec une courbe d'apprentissage raide.

## Ce que ça fait vraiment
Guide installation, démarrage, connexions API, fiches de personnages, prompts, world info, extensions et contribution.
Le site est assemblé par Retype.

## Comment c'est branché
```mermaid
flowchart TD
  A["readme.md"] --> B["Installation/index.md"]
  B --> C["quick-start.md"]
  C --> D["API_Connections"]
  C --> E["Characters"]
  E --> F["Prompts"]
  F --> G["worldinfo.md"]
  K["retype.yml"] --> A
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Documentation gratuite (AGPL-3.0). L'application exige Node 20+ et un backend LLM, local ou payant.
Pour l'inférence locale, GPU NVIDIA série 3000 avec 6 Go conseillé.

## Ce que ce n'est pas
Pas l'application elle-même, et SillyTavern ne fournit pas de modèle.

## Alternatives
- TavernAI : projet d'origine dont SillyTavern est issu.

## Pour toi
Ignorer pour le travail, mais les pages sur le RAG intégré et le world info illustrent la gestion du contexte.

