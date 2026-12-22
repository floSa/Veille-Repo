---
schema: 1
depot: FossifyOrg/Phone
source_readme_sha: 13d114f45743864e
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# FossifyOrg/Phone

> **Application de téléphone** Android libre, sans publicité, pour ceux qui tiennent à leur vie privée.

## Le problème
Les applications d'appel préinstallées peuvent demander des permissions larges ou afficher de la publicité.

## Ce que ça fait vraiment
Elle remplace l'application téléphone, avec une apparence et des réglages personnalisables.
Le README reste général : il annonce l'absence de publicité et de permissions intrusives.
Les fonctions d'appel précises ne sont pas détaillées.

## Comment c'est branché
```mermaid
flowchart TD
  gradle["build.gradle.kts"] --> mod["app/build.gradle.kts"]
  libs["libs.versions.toml"] --> mod
  mod --> src["app/src"]
  lint["detekt.yml et lint.xml"] --> src
  src --> lane["fastlane/Fastfile"]
  lane --> meta["fastlane/metadata"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. 174 issues ouvertes : vérifier le comportement sur ton appareil avant d'en faire l'application par défaut.

## Ce que ce n'est pas
Ce n'est pas un service de téléphonie ni de VoIP.
La promesse de confidentialité ne couvre pas l'opérateur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utilitaire de téléphone sans lien avec ton métier.

