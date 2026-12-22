---
schema: 1
depot: plenaryapp/awesome-rss-feeds
source_readme_sha: 6da2407bcc9d662e
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# plenaryapp/awesome-rss-feeds

> **Répertoire de flux RSS en OPML, classés par pays et par thème.**

## Le problème
Trouver des flux fiables pour démarrer un agrégateur est long.
Un lecteur neuf reste vide.

## Ce que ça fait vraiment
Environ 500 flux recommandés par thème et plus de 250 sources d'actualité par pays.
Chaque liste existe en OPML avec et sans catégories.
Elle alimente l'application Android Plenary.

## Comment c'est branché
```mermaid
flowchart TD
  rd["README.md"] --> rec["recommended/with_category"]
  rd --> cou["countries/with_category"]
  fx["awesome-rss-fixup.sh"] --> rec
  fx --> cou
  rec --> rwo["recommended/without_category"]
  cou --> cwo["countries/without_category"]
```

## Essayer
Aucune commande documentée : importer un fichier OPML dans un lecteur RSS.

## Coût et pièges
Gratuit, licence CC0.
La validité des adresses n'est pas garantie ; certaines sont en HTTP ou visent d'anciens services.

## Ce que ce n'est pas
Ce n'est ni un agrégateur ni une API.
Ce n'est pas un jeu de données d'articles : seulement des adresses de flux.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : point de départ libre pour un corpus d'actualités ou une veille automatisée, à condition de tester les flux avant.

