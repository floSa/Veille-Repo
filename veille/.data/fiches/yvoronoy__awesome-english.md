---
schema: 1
depot: yvoronoy/awesome-english
source_readme_sha: 1bbbcda5fc27a11f
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# yvoronoy/awesome-english

> **Liste de ressources** pour apprendre l'anglais par compétence, à tous les niveaux.

## Le problème
Les ressources d'apprentissage sont dispersées et de qualité inégale.

## Ce que ça fait vraiment
Classe podcasts, radios, sites, chaînes, livres, outils d'écriture, grammaire, vocabulaire, tests et cours.
Décrit des méthodes : input compréhensible, shadowing, extraction de phrases, lecture extensive.
Propose des usages des LLM pour s'entraîner.
Un script génère des pages de redirection pour suivre les clics.

## Comment c'est branché
```mermaid
flowchart TD
  MD["readme.md"] --> SCR["generate-tracked-links.mjs"]
  MAP["link-map.json"] --> SCR
  SCR --> ANKI["go/anki/index.html"]
  SCR --> NPR["go/npr/index.html"]
  HEAD["_includes/head-custom.html"] --> ANKI
```

## Essayer
Aucune commande documentée : on lit la liste.

## Coût et pièges
La liste est gratuite, mais plusieurs services cités sont payants ou en essai limité.
Certains liens passent par des pages de suivi.

## Ce que ce n'est pas
Pas un cours structuré ni une évaluation des ressources.
La liste contient des produits récents peu éprouvés.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller : les podcasts tech et l'usage des LLM peuvent servir à travailler l'anglais professionnel, sans lien avec le métier lui-même.

