---
schema: 1
depot: risin42/NagramX
source_readme_sha: 1595212f94dae7bc
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [clé d'API, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, archivé, dépend d'un SaaS]
verdict: ignorer
---

# risin42/NagramX

> **Client Telegram Android modifié**, archivé, conservé pour référence ou pour un fork.

## Le problème
Le client officiel ne propose pas les réglages que certains utilisateurs attendent.

## Ce que ça fait vraiment
Client Telegram dérivé, dont le code est dans TMessagesProj avec une couche native.
Le README ne détaille pas ses fonctions propres.
Les versions passées restent sur GitHub Releases et Telegram.

## Comment c'est branché
```mermaid
flowchart TD
  B1["build.gradle"] --> A1["TMessagesProj/build.gradle"]
  B2["buildSrc"] --> A1
  A1 --> A2["TMessagesProj/src"]
  A1 --> A3["TMessagesProj/jni"]
  A2 --> A3
  T2["upload.py"] --> A1
```

## Essayer
```bash
git clone --recursive --shallow-submodules https://github.com/risin42/NagramX.git NagramX
git submodule update --init --recursive --depth=1
```

## Coût et pièges
Identifiants API Telegram, clé de signature et fichiers Firebase et Maps à fournir pour compiler.

## Ce que ce n'est pas
Plus maintenu : ni correctifs ni support.
Pas un client officiel Telegram.

## Alternatives
Aucune alternative recommandée ; le README cite Nekogram et AyuGram dans ses remerciements.

## Pour toi
À ignorer : projet archivé, donc sans correctifs de sécurité, et sans usage data.

