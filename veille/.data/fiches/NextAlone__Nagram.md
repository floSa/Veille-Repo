---
schema: 1
depot: NextAlone/Nagram
source_readme_sha: ad1d1d687e9e3d35
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# NextAlone/Nagram

> Client Telegram alternatif pour Android, dérivé de NekoX, avec des options supplémentaires.

## Le problème
Le client officiel offre peu de réglages fins.
Certains usages demandent plus de comptes, de traduction ou d'options de proxy.

## Ce que ça fait vraiment
Ajoute à la base NekoX des actions comme la fusion de messages, l'annulation et la copie forcée.
Gère un nombre illimité de comptes, des proxys, la traduction et l'intégration OpenKeychain.
Se décline en plusieurs variantes de build (standard, autonome, Huawei, HockeyApp).

## Comment c'est branché
```mermaid
flowchart TD
  GR["build.gradle"] --> APP["TMessagesProj_App"]
  APP --> SRC["TMessagesProj/src"]
  HW["TMessagesProj_AppHuawei"] --> SRC
  SRC --> JNI["TMessagesProj/jni"]
  SRC --> PGP["openpgp-api"]
```

## Essayer
```bash
git submodule update --init --recursive
./run init libs
./run libs native
./gradlew assembleRelease
```

## Coût et pièges
Compte Telegram requis. Compiler demande le SDK et le NDK Android, des identifiants API et la suppression du contrôle de signature.
Les proxys intégrés (VMess, Shadowsocks, etc.) ne sont plus maintenus.

## Ce que ce n'est pas
Pas un client officiel : la confiance repose sur le mainteneur du fork.
Le nom et l'icône ne sont pas réutilisables dans une version redistribuée.

## Alternatives
Aucun dépôt alternatif présenté ; NekoX et Nekogram sont cités comme projets parents.

## Pour toi
À ignorer : messagerie personnelle, sans apport pour un travail data ou IA.

