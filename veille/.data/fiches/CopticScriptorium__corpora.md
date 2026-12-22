---
schema: 1
depot: CopticScriptorium/corpora
source_readme_sha: e565a876589fffef
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: surveiller
---

# CopticScriptorium/corpora

> **Corpus coptes annotés** en plusieurs formats, pour linguistes et traitement automatique des langues.

## Le problème
Le copte dispose de peu de données annotées exploitables par des outils d'analyse.

## Ce que ça fait vraiment
Publie des textes en CoNLL-U, relANNIS, PAULA XML, TEI et TreeTagger SGML : segmentation, étiquetage, dépendances, entités et liens Wikipédia. La qualité est marquée `automatic`, `checked` ou `gold` et agrégée dans meta.json.

## Comment c'est branché
```mermaid
flowchart TD
  SMARK["sahidica.mark"] --> TT["dossier TT"]
  AP["apophthegmata.patrum"] --> TT
  TT --> CONLLU["CONLLU"]
  TT --> TEI["TEI"]
  TT --> META["meta.json"]
  SMARK --> CT["coptic-treebank"]
```

## Essayer
Aucune commande documentée ; consultation sur data.copticscriptorium.org.

## Coût et pièges
Gratuit. Des doublons existent (treebank, livres bibliques, témoins parallèles marqués `redundant="yes"`) : filtrer avant découpage train/test. Les métadonnées de corpus sont seulement en PAULA et relANNIS.

## Ce que ce n'est pas
Ce n'est pas un corpus entièrement validé : une grande partie est annotée automatiquement. Aucune licence reconnue par GitHub.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu fais du NLP en langues peu dotées : niveaux de qualité explicites, mais licence à clarifier.

