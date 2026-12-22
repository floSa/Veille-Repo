---
schema: 1
depot: ossu/computer-science
source_readme_sha: a82f4ebfd2f1ead3
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# ossu/computer-science

> **Cursus d'informatique** autodidacte, bâti sur des cours en ligne, équivalent visé d'une licence universitaire.

## Le problème
Les cours en ligne abondent mais ne forment pas un parcours : sans ordre ni prérequis, on accumule des lacunes.

## Ce que ça fait vraiment
Un programme en quatre étapes : introduction, tronc commun, spécialisation au choix et projet final.
Chaque cours affiche durée, charge hebdomadaire et prérequis, selon les recommandations CS 2013.
Il couvre mathématiques, systèmes, algorithmique, sécurité, bases de données et machine learning, avec une communauté Discord.

## Comment c'est branché
```mermaid
flowchart TD
  prereq["Prerequisites"] --> intro["Intro CS"]
  intro --> core["Core CS"]
  core --> advanced["Advanced CS"]
  advanced --> final["Final project"]
  readme["README.md"] --> core
  coursepages["coursepages/**"] --> readme
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
Aucune commande documentée : on suit le README, avec un tableur à copier pour estimer sa date de fin.

## Coût et pièges
Environ 2 ans à 20 heures par semaine. La plupart des contenus sont gratuits, certaines évaluations sur Coursera ou edX sont payantes.

## Ce que ce n'est pas
Pas un diplôme ni une formation professionnelle courte. La disponibilité des cours externes peut changer sans que le programme suive aussitôt.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Pioche les modules mathématiques, algèbre linéaire ou probabilités pour combler une lacune précise ; le cursus entier est disproportionné si tu exerces déjà.

