---
schema: 1
depot: Gzh0821/pvzg_site
source_readme_sha: becf546709c945c0
ecrite_le: 2026-12-22
nature: doc
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# Gzh0821/pvzg_site

> **Site web** d'une réécriture web de Plants vs Zombies 2, pour ses joueurs.

## Le problème
Les joueurs ont besoin d'un endroit pour télécharger le jeu, lire les guides et signaler des bogues.

## Ce que ça fait vraiment
Site VuePress multilingue (anglais, espagnol, russe, chinois) avec composants partagés, traductions via Crowdin et scripts de vérification de l'almanach et de l'éditeur de niveaux. Le jeu lui-même vit dans un autre dépôt ; une image Docker permet de le déployer en local.

## Comment c'est branché
```mermaid
flowchart TD
  A[".vuepress config.ts"] --> B["src/en"]
  A --> C["src/components"]
  D["crowdin.yml"] --> B
  E["check-almanac-pages.mjs"] --> B
  A --> F["wrangler.jsonc"]
  G["package.json"] --> A
```

## Essayer
Aucune commande documentée : le README renvoie au jeu en ligne et à une image Docker.

## Coût et pièges
Gratuit. La version en ligne peut être en retard et lente. La licence Apache couvre ce dépôt, pas les droits sur la franchise d'origine.

## Ce que ce n'est pas
Pas le code du jeu ni un produit officiel de l'éditeur de la franchise.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : site de jeu amateur, sans rapport avec la data ou le MLOps.

