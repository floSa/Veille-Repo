---
schema: 1
depot: session-foundation/session-android
source_readme_sha: 5f031cd10cc4e1e1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# session-foundation/session-android

> **Messagerie Android** décentralisée qui route les messages en oignon, pour les utilisateurs soucieux d'anonymat.

## Le problème
Les messageries centralisées voient l'adresse IP des utilisateurs et stockent les messages sur leurs propres serveurs.

## Ce que ça fait vraiment
L'application parle aux Oxen Service Nodes, des nœuds répartis qui gardent les messages hors ligne et assurent le routage en oignon pour masquer l'IP. Les versions publiées sont signées, et le README explique comment vérifier la signature des APK.

## Comment c'est branché
```mermaid
flowchart TD
  GR["gradle/libs.versions.toml"] --> BL["build-logic/"]
  BL --> APP["app/src/"]
  COM["common/"] --> APP
  CD["content-descriptions/"] --> APP
  SC["scripts/"] --> DR[".drone.yml"]
  DR --> APP
```

## Essayer
Installation par Google Play, F-Droid ou APK. Vérification d'une version :
```bash
wget https://github.com/jagerman.gpg
gpg --import jagerman.gpg
sha256sum session-$SESSION_VERSION-universal.apk
grep universal.apk signature.asc
```

## Coût et pièges
Gratuit. La compilation est décrite dans RELEASE.md. Les contributions vont sur la branche `dev`.

## Ce que ce n'est pas
Pas le serveur : le réseau de nœuds vit ailleurs. L'anonymat repose sur ce réseau, que ce dépôt ne permet pas d'évaluer.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer dans une veille data ou IA : c'est une application grand public sans brique réutilisable pour vous.

