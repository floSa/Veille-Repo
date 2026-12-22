---
schema: 1
depot: YenalyLiew/Han1meViewer
source_readme_sha: 57af91fd8769a0e4
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# YenalyLiew/Han1meViewer

> **Application Android de visionnage de vidéos, publiée à des fins d'apprentissage.**

## Le problème
Non documenté par le README.

## Ce que ça fait vraiment
Application Android (7.0 minimum) de visionnage, d'après l'analyse du code.
Elle est découpée en deux modules Gradle : app pour l'interface, yenaly_libs pour les utilitaires partagés.
Le README ne détaille aucune fonction.

## Comment c'est branché
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> ABG["app/build.gradle.kts"]
  SET --> YBG["yenaly_libs/build.gradle.kts"]
  TOML["gradle/libs.versions.toml"] --> ABG
  ABG --> APP["app/src"]
  YBG --> YL["yenaly_libs/src"]
  YL --> APP
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit ; le README précise qu'il ne fournit ni mode de téléchargement ni mode d'emploi.
Dernier push de plus d'un an.

## Ce que ce n'est pas
Pas un produit documenté ni destiné à être distribué : usage annoncé d'apprentissage et d'échange de code.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, faute de documentation et de lien avec la data ou l'IA.

