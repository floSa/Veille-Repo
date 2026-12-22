---
schema: 1
depot: DanXi-Dev/DanXi
source_readme_sha: aacf8357fcc23942
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# DanXi-Dev/DanXi

> **Application Flutter** regroupant les services de campus pour les étudiants de l'université Fudan.

## Le problème
Carte de campus, emploi du temps, salles libres et notes sont dispersés sur plusieurs services universitaires.

## Ce que ça fait vraiment
Elle affiche solde et dépenses de carte, fréquentation des cantines, salles vides, cours, examens, moyenne, navettes et un forum. Elle se connecte par l'authentification de Fudan et garde les cookies localement.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> home["home_page.dart"]
  home --> feat["feature_registers.dart"]
  feat --> ecard["ecard_repository.dart"]
  ecard --> uis["uis_login_tool.dart"]
  uis --> cookie["persistent_cookie_jar.dart"]
  home --> forum["forum_repository.dart"]
```

## Essayer
```shell
flutter pub get
flutter pub global activate intl_utils
dart run intl_utils:generate
dart run build_runner build
```

## Coût et pièges
Un compte Fudan est nécessaire. Sous Linux, libsecret, gtk3 et wpewebkit sont requis, et la vue web peut rester noire sur certains GPU AMD.

## Ce que ce n'est pas
Ce n'est pas une application universitaire générique : elle est faite pour les services d'un seul établissement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : sans compte Fudan l'application ne sert à rien, et le code n'apporte rien à la data.

