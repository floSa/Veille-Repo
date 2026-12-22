---
schema: 1
depot: SagerNet/sing-box-for-android
source_readme_sha: 39b54303c0763453
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# SagerNet/sing-box-for-android

> **Client Android** expérimental pour sing-box, une plateforme de proxy universelle.

## Le problème
Utiliser sing-box sur un téléphone demande une application cliente.

## Ce que ça fait vraiment
Le README dit seulement qu'il s'agit d'un client Android expérimental et renvoie à la documentation en ligne.
Le code tient dans un module `app`, avec une base Room et la bibliothèque `libxposed-api` embarquée.
Les fonctions précises ne sont pas documentées dans le dépôt.

## Comment c'est branché
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> mod["app/build.gradle.kts"]
  libs["gradle/libs.versions.toml"] --> mod
  mod --> src["app/src"]
  src --> sch["app/schemas"]
  xp["third_party/libxposed-api"] --> src
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut un serveur ou un fournisseur de proxy, qui n'est pas inclus.
La licence n'est pas identifiée par GitHub : la lire avant toute réutilisation.

## Ce que ce n'est pas
Ce n'est pas un service VPN ni un fournisseur de serveurs.
Ce n'est pas le coeur sing-box, seulement l'interface Android.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : client réseau sans documentation locale et sans lien avec la data ou l'IA.

