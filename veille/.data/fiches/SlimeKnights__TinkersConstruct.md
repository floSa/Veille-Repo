---
schema: 1
depot: SlimeKnights/TinkersConstruct
source_readme_sha: 9b64013376a017b8
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# SlimeKnights/TinkersConstruct

> **Mod Minecraft Forge** pour fabriquer et modifier des outils à partir de nombreux matériaux.

## Le problème
Les outils de Minecraft cassent et se personnalisent peu.

## Ce que ça fait vraiment
Les outils sont assemblés à partir de pièces, ne disparaissent pas, se nomment et se modifient.
Les pièces se forgent au Part Builder ou en fondant des métaux dans une fonderie multibloc.
Des datapacks et des addons peuvent l'étendre.

## Comment c'est branché
```mermaid
flowchart TD
  set["settings.gradle"] --> build["build.gradle"]
  build --> main["src/main/"]
  main --> gen["src/generated/"]
  main --> test["src/test/"]
  tex["project_files/material_maker/"] --> main
```

## Essayer
```bash
gradlew build
```
Git doit être dans le PATH ; le projet s'importe comme projet Gradle dans IDEA.

## Coût et pièges
Gratuit ; besoin de Java et de Minecraft avec Forge. En cas de souci Gradle : `gradlew clean` et `gradlew cleanCache`.

## Ce que ce n'est pas
Ce n'est pas un logiciel autonome.
La signature des jars est seulement informative.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : mod de jeu, sans lien avec la data ou l'IA.

