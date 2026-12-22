---
schema: 1
depot: github/opensource.guide
source_readme_sha: 4d890738ca830487
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# github/opensource.guide

> **Guides pratiques** pour lancer, animer et rejoindre un projet open source.

## Le problème
Les mainteneurs débutants manquent de repères sur la communauté, la gouvernance et les contributions.

## Ce que ça fait vraiment
Des articles en Markdown, traduits, rassemblent des pratiques illustrées par des exemples et citations.
Le site statique est construit avec Jekyll et testé en intégration continue.
Le contenu est sous CC-BY-4.0.

## Comment c'est branché
```mermaid
flowchart TD
  ART["_articles/"] --> JK["Jekyll"]
  LOC["_data/locales/"] --> JK
  LAY["_layouts/"] --> JK
  CI["jekyll.yml"] --> BLD["script/build"]
  BLD --> JK
  JK --> PAGES["Site statique"]
```

## Essayer
Aucune commande documentée dans le README : lire sur https://opensource.guide/.

## Coût et pièges
Gratuit. Les auteurs précisent qu'ils ne sont pas juristes.

## Ce que ce n'est pas
Pas un conseil juridique sur les licences.
Pas un outil, seulement de la lecture.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : à consulter le jour où tu publies ou maintiens un outil data ouvert.

