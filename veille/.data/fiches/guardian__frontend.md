---
schema: 1
depot: guardian/frontend
source_readme_sha: 7cd9034cd55e0f5d
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# guardian/frontend

> **Backend Scala** du site theguardian.com, publié par le journal.

## Le problème
Servir un grand site d'actualité exige des réponses rapides et cachables.

## Ce que ça fait vraiment
Ensemble d'applications Play Framework par domaine, partageant le code commun.
Produit du JSON pour le service de rendu externe, Dotcom Rendering.
Impose des règles : une seule E/S par requête, moins de 500 ms en moyenne, coupure à 2 secondes.

## Comment c'est branché
```mermaid
flowchart TD
  SBT["build.sbt"] --> ART["article/app"]
  SBT --> SPO["sport/app"]
  ART --> COM["common/app"]
  SPO --> COM
  FAC["facia/app"] --> COM
  WP["webpack.config.js"] --> TL["tools/__tasks__"]
```

## Essayer
Aucune commande dans le README ; voir le guide d'installation dans docs.

## Coût et pièges
Besoin réel : Scala, SBT et make, avec des accès internes probables non décrits ici.
Licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas un CMS réutilisable.
Le rendu des pages n'est pas dans ce dépôt.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer, sauf pour ses principes de performance d'API (une E/S par requête, tout cachable), transposables à un service de modèle.

