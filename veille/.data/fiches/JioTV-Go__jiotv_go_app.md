---
schema: 1
depot: JioTV-Go/jiotv_go_app
source_readme_sha: b596d1bff7e69ee3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# JioTV-Go/jiotv_go_app

> **Application Android** native pour regarder JioTV, avec export de listes M3U.

## Le problème
Regarder JioTV sur différents appareils Android ou dans un lecteur IPTV externe.

## Ce que ça fait vraiment
APK unique pour Android 5 et plus, avec assistant de configuration et lecteur intégré.
Le mode simple se configure seul.
Le mode expert permet de régler serveur et ports et de générer des listes M3U pour VLC ou TiviMate.

## Comment c'est branché
```mermaid
flowchart TD
  A["settings.gradle"] --> B["app/build.gradle"]
  C["gradle/libs.versions.toml"] --> B
  D["app/version.gradle"] --> B
  B --> E["app/src"]
  F["proguard-rules.pro"] --> B
  B --> G["app/release"]
```

## Essayer
Aucune commande documentée : installer l'APK depuis les releases.

## Coût et pièges
Il faut un compte JioTV, service indien. L'accès hors application officielle peut enfreindre ses conditions (non documenté).

## Ce que ce n'est pas
Ce n'est pas un fournisseur de chaînes ni l'application officielle.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un lecteur TV pour le marché indien, sans rapport avec la data.

