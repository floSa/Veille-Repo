---
schema: 1
depot: cplusplus/papers
source_readme_sha: 6a53c67652706734
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence non déclarée]
verdict: ignorer
---

# cplusplus/papers

> **Suivi par issues GitHub des propositions du comité C++ (WG21), pour ses membres.**

## Le problème
Un comité de normalisation traite beaucoup de propositions en parallèle. Sans suivi, on ne sait pas où chacune en est.

## Ce que ça fait vraiment
Chaque proposition en cours d'examen a une issue ouverte, dont les labels indiquent le statut. Des scripts Perl et shell analysent les listes de papiers, créent les issues et les pages wiki par l'API GitHub, et génèrent des pages HTML. La discussion sur le fond n'a pas lieu ici.

## Comment c'est branché
```mermaid
flowchart TD
  NUM["scripts/get-paper-numbers.pl"] --> PP["scripts/parse-papers.pl"]
  GET["scripts/github-get.sh"] --> PP
  PP --> ISS["scripts/create-issues.pl"]
  ISS --> POST["scripts/github-post.sh"]
  WIKI["scripts/create-wiki-pages.pl"] --> POST
  NB["scripts/parse-nbcomments.pl"] --> HTML["scripts/create-ewg-html.pl"]
```

## Essayer
Aucune commande documentée dans le README. Il suffit de consulter les issues.

## Coût et pièges
Gratuit à consulter. Les scripts écrivent sur GitHub et ne visent que la gestion du comité.

## Ce que ce n'est pas
Ni un forum de discussion technique, ni la norme C++, ni une bibliothèque. Aucune licence n'est déclarée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu suis une évolution précise du C++, car c'est un tableau de bord de comité sans usage data ou MLOps.

