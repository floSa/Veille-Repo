---
schema: 1
depot: aenu1/aps3e
source_readme_sha: 64325a9693b27ca1
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: freemium
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# aenu1/aps3e

> **Émulateur PS3** pour Android, distribué en version gratuite et version de don.

## Le problème
Les jeux PS3 ne tournent pas sur téléphone sans émulateur. Le README n'en dit pas plus.

## Ce que ça fait vraiment
D'après la description, application Android construite avec Gradle. Le détail du code source et des fonctions n'est pas documenté. Le README donne seulement les liens de version, la FAQ et la compilation.

## Comment c'est branché
```mermaid
flowchart TD
  SET["settings.gradle"] --> BAK["app/build.gradle.bak"]
  ROOT["build.gradle"] --> BAK
  LIBS["gradle/libs.versions.toml"] --> BAK
  SRC["app/src"] --> BAK
  KEY["testkey.pk8 et testkey.x509.pem"] --> BAK
```

## Essayer
Aucune commande documentée : renommer `app/build.gradle.bak` en `app/build.gradle`, compléter la signature et compiler avec Android Studio sous Windows.

## Coût et pièges
Version gratuite et version payante par don. La licence se trouve en tête de fichiers et dans certains dossiers, à vérifier au cas par cas.

## Ce que ce n'est pas
Ce n'est pas un projet documenté : pas de compatibilité, de configuration matérielle ni de liste de jeux dans le README.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : émulation de jeux sans apport data ou IA, et licence floue qui interdit de réutiliser le code sans vérification.

