---
schema: 1
depot: venera-app/venera
source_readme_sha: 7e983fd92cda9fc2
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [archivé, licence copyleft]
verdict: ignorer
---

# venera-app/venera

> **Lecteur de bandes dessinées** Flutter pour fichiers locaux et sources en ligne.

## Le problème
Les lectures sont dispersées entre fichiers locaux et sites aux interfaces différentes.

## Ce que ça fait vraiment
Lit des comics locaux ou distants, gère favoris, téléchargements et historique.
Les sources en ligne sont des scripts JavaScript exécutés par l'application.
Selon la source, on peut se connecter, commenter et noter.
Un mode sans interface est documenté à part.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> home["pages/home_page.dart"]
  home --> reader["pages/reader/reader.dart"]
  home --> cs["comic_source.dart"]
  cs --> js["foundation/js_engine.dart"]
  cs --> dio["network/app_dio.dart"]
  reader --> hist["foundation/history.dart"]
```

## Essayer
```bash
flutter build apk
```

## Coût et pièges
Gratuit, mais il faut installer Flutter et Rust pour compiler.
Le projet est abandonné par son auteur, avec 142 issues ouvertes.

## Ce que ce n'est pas
Pas un catalogue de contenus : les sources sont à fournir.
Les scripts de sources tiers sont du code exécuté dans l'application : à ne charger que si l'on s'y fie.

## Alternatives
Aucune citée dans le README, qui invite à forker.

## Pour toi
À ignorer : application de loisir archivée, sans apport pour un travail data ou IA.

