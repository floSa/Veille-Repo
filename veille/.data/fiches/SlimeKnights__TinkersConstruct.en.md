# SlimeKnights/TinkersConstruct

> **Minecraft Forge mod** for crafting and modifying tools from many materials.

## The problem
Minecraft tools break and offer little customisation.

## What it actually does
Tools are assembled from parts, do not disappear, can be named and modified.
Parts are made at the Part Builder or by melting metals in a multiblock smeltery.
Datapacks and addons can extend it.

## How it is wired
```mermaid
flowchart TD
  set["settings.gradle"] --> build["build.gradle"]
  build --> main["src/main/"]
  main --> gen["src/generated/"]
  main --> test["src/test/"]
  tex["project_files/material_maker/"] --> main
```

## Trying it
```bash
gradlew build
```
Git must be on the PATH; the project imports as a Gradle project in IDEA.

## Cost and gotchas
Free; needs Java and Minecraft with Forge. In case of Gradle trouble: `gradlew clean` and `gradlew cleanCache`.

## What it is not
It is not standalone software.
Jar signing is only informative.

## Alternatives
No alternative named in the README.

## For you
Skip: a game mod, unrelated to data or AI.
