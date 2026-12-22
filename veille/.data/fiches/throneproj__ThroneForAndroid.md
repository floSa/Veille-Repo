---
schema: 1
depot: throneproj/ThroneForAndroid
source_readme_sha: 32760d45bd922be7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# throneproj/ThroneForAndroid

> **Client proxy Android** fondé sur sing-box, gérant profils, abonnements et règles.

## Le problème
Configurer plusieurs proxys et règles de routage sur téléphone est fastidieux, surtout à partager avec le poste de bureau.

## Ce que ça fait vraiment
Fonctionne en VPN ou proxy seul, avec profils de routage à règles. Partage le cœur et le modèle de données de Throne bureau : profils, liens et sauvegardes `.thrbackup` passent de l'un à l'autre.

## Comment c'est branché
```mermaid
flowchart TD
  GR["app/build.gradle.kts"] --> SRC["app/src Kotlin"]
  SRC --> SCH["app/schemas"]
  BS["buildSrc"] --> GR
  REP["repositories.gradle.kts"] --> GR
  REL["release_assets.py"] --> GR
  DG["tools/diagnostics"] --> SRC
```

## Essayer
Aucune commande documentée : installer l'APK des releases et vérifier avec `SHA256SUMS`.

## Coût et pièges
Gratuit, mais il faut des serveurs ou abonnements proxy. Les versions 2.x ne s'installent pas par-dessus 1.x et les configurations ne sont pas migrées.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de proxys. Shadowsocks et Clash ne sont que partiellement pris en charge.

## Alternatives
- MatsuriDayo/NekoBoxForAndroid : client dont il s'inspire.
- SagerNet/sing-box : le moteur seul.

## Pour toi
À ignorer : outil de réseau personnel, sans lien avec la data ou le MLOps.

