---
schema: 1
depot: mozilla-mobile/firefox-ios
source_readme_sha: 2dfd1f47d52a9db8
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# mozilla-mobile/firefox-ios

> **Code source des navigateurs Firefox et Focus pour iOS.**

## Le problème
Un navigateur mobile respectueux de la vie privée doit avoir un code auditable.

## Ce que ça fait vraiment
Monorepo Swift des deux applications, avec paquets partagés `BrowserKit` et composants Rust de Mozilla. Compilation et tests par Taskcluster et Bitrise.

## Comment c'est branché
```mermaid
flowchart TD
  FX["firefox-ios/Client"] --> BK["BrowserKit"]
  FX --> MRC["MozillaRustComponents"]
  FX --> SH["firefox-ios/Shared"]
  FC["focus-ios/Blockzilla"] --> BK
  BR["bitrise/common.yml"] --> FX
```

## Essayer
Aucun bloc de commandes : cloner, vérifier `xcode-select -p`, puis suivre les README des projets.

## Coût et pièges
Gratuit. Il faut un Mac avec Xcode.

## Ce que ce n'est pas
Pas le moteur Gecko d'après ce README, ni le Firefox de bureau ou Android.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile seulement pour étudier une grande base Swift ; sans lien avec la data.

