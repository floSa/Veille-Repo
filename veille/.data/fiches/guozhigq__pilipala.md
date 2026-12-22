---
schema: 1
depot: guozhigq/pilipala
source_readme_sha: 1f5eb0401b3e01be
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, archivé, dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# guozhigq/pilipala

> **Client mobile Flutter non officiel pour BiliBili, sur Android et iOS.**

## Le problème
L'application officielle BiliBili ne convient pas à ceux qui veulent un client libre et plus sobre.

## Ce que ça fait vraiment
Recommandations, direct, séries, classements, lecture avec gestes, vitesse, sous-titres et danmaku, recherche, commentaires et gestion du compte. Les API sont relevées sur le site officiel.

## Comment c'est branché
```mermaid
flowchart TD
  P["lib/pages"] --> C["controller.dart"]
  C --> H["lib/http"]
  H --> M["lib/models"]
  H --> API["API BiliBili"]
  P --> PL["lib/plugin"]
```

## Essayer
Aucune commande documentée ; téléchargement par les Releases ou F-Droid.

## Coût et pièges
Dépôt archivé : tout changement de l'API BiliBili peut casser l'application sans correctif.

## Ce que ce n'est pas
Pas un produit officiel ni un moyen de débloquer des contenus. Les versions bureau et tablette ne sont pas visées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Projet figé et sans lien avec la data, à écarter.

