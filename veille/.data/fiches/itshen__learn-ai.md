---
schema: 1
depot: itshen/learn-ai
source_readme_sha: b80f4cdd875f13c7
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# itshen/learn-ai

> Cours en chinois, en diapositives HTML, sur les produits IA, pour chefs de produit.

## Le problème
Comprendre les LLM, les agents et leur mise en production demande de rassembler des sources éparses.

## Ce que ça fait vraiment
Sept parties et une annexe : 54 thèmes, plus de 180 diapositives interactives.
Couvre contexte, injection de prompt, agents, RAG avec Milvus, coûts, évaluation d'outils et analyse de Grok Build.
Chaque page est un fichier HTML autonome.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> SL["slides/"]
  PG["slides/playground"] --> SL
  DS["docs/seo-geo"] --> BS["build-seo-foundations.py"]
  BS --> SL
  SN["sync-seo-nav.mjs"] --> SL
  CK["check-seo-geo.py"] --> SL
```

## Essayer
Aucune commande : ouvrir `slides/home.html` ou `slides/learn.html` dans un navigateur.

## Coût et pièges
Contenu en chinois ; l'AGPL-3.0 impose attribution et partage des versions dérivées.

## Ce que ce n'est pas
Ce n'est pas un cours avec code exécutable ni une référence d'ingénierie approfondie.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu lis le chinois : le parcours sur le contexte, les agents et les coûts peut nourrir une formation interne.

