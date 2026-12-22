---
schema: 1
depot: wordpress-mobile/WordPress-Android
source_readme_sha: 438f2a21fa8fd167
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer, Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# wordpress-mobile/WordPress-Android

> Application Android officielle WordPress, pour administrateurs de sites et contributeurs mobiles.

## Le problème
Gérer un site WordPress depuis un téléphone est malcommode avec la seule interface web.

## Ce que ça fait vraiment
On s'y connecte à un site auto-hébergé ou à un compte WordPress.com.
Le code s'organise autour du module WordPress et de bibliothèques internes.
FluxC gère les échanges avec les serveurs.
Buildkite et fastlane compilent et publient.

## Comment c'est branché
```mermaid
flowchart TD
  gr["WordPress/build.gradle"] --> app["WordPress/src"]
  app --> flux["libs/fluxc"]
  app --> ed["libs/editor"]
  app --> img["libs/image-editor"]
  bk[".buildkite/pipeline.yml"] --> fl["fastlane/lanes"]
```

## Essayer
```bash
./gradlew assembleWordPressDebug
./gradlew installWordPressDebug
./gradlew :WordPress:testWordPressDebugUnitTest
```

## Coût et pièges
Android Studio, npm et JDK 11 recommandés ; les fonctions WordPress.com demandent tes propres identifiants OAuth2.

## Ce que ce n'est pas
Pas le serveur WordPress.
La connexion Google échoue toujours dans les builds de contributeurs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : grande application Android, sans brique utile à un pipeline data ou IA.

