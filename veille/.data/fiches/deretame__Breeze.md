---
schema: 1
depot: deretame/Breeze
source_readme_sha: 935c62c0f69e006b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# deretame/Breeze

> **Lecteur de bandes dessinées multiplateforme à plugins, pour lecteurs sur mobile et bureau.**

## Le problème
Lire des BD issues de sources multiples impose une application ou un site par source.
Les habitudes et la bibliothèque restent éparpillées entre appareils.

## Ce que ça fait vraiment
Application Flutter avec écrans de lecture et bibliothèque, pour Android, iOS, Windows, macOS et Linux.
Un noyau Rust exécute les plugins de sources avec rquickjs et gère le stockage LMDB.
Des sauvegardes WebDAV sont prévues côté réseau, et la super-résolution d'images sur iOS et macOS.
Les plugins sont annoncés en bêta.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> page["lib/page"]
  page --> service["lib/service"]
  service --> net["lib/network - webdav.dart"]
  service --> rsrc["rust/src - lib.rs"]
  rsrc --> qjs["rust/rquickjs_playground"]
  rsrc --> lmdb["rust/lmdb_vl32"]
```

## Essayer
```bash
brew tap deretame/breeze
brew install --cask breeze
```

## Coût et pièges
Gratuit ; sur macOS l'application n'est pas signée et demande `xattr -cr`.
Compiler exige Flutter, Rust, LLVM, un JDK et le NDK Android.

## Ce que ce n'est pas
Ce n'est pas un service de contenus : les sources viennent de plugins, dont plusieurs pour adultes.
L'API de plugins peut changer ; le README déconseille de développer dessus.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data / IA : c'est un lecteur de loisir, et seul le pont Flutter-Rust avec moteur JS embarqué mérite un coup d'œil technique.

