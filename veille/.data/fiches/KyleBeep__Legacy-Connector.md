---
schema: 1
depot: KyleBeep/Legacy-Connector
source_readme_sha: e624e5ec6687a07b
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: ignorer
---

# KyleBeep/Legacy-Connector

> **Mod NeoForge 1.21.1** qui charge des mods Forge anciens sans les modifier, pour joueurs Minecraft.

## Le problème
Beaucoup de mods n'existent que sur de vieilles versions de Minecraft et n'ont jamais été portés.
Sans traduction au chargement, ils restent inutilisables à côté des mods modernes.

## Ce que ça fait vraiment
Traduit chaque ancien jar au lancement et le fait tourner comme un mod NeoForge, sans toucher à l'original.
Fournit les API d'époque : blocs, objets, génération du monde, paquets, rendu.
Remplace des bibliothèques obsolètes par des équivalents modernes (Curios, JEI, Jade).
Met les traductions en cache et écrit un rapport par jar dans les logs.

## Comment c'est branché
```mermaid
flowchart TD
  gb["build.gradle"] --> load["loader/src - chargement"]
  load --> main["src/main - traduction des API"]
  test["src/test"] --> main
  mods["testmods"] --> load
  compat["tools/compat"] --> data["docs/data"]
  ex["examples - mods API"] --> main
```

## Essayer
```bash
./gradlew bundleJar
./gradlew build
```

## Coût et pièges
Demande NeoForge 21.1.x, Java 21, TerraBlender ; JDK 21 pour compiler.
La maturité varie selon la version visée : sauvegarder ses mondes. Certains coremods exigent le jar client d'origine.

## Ce que ce n'est pas
Pas un mod Fabric ni Forge : NeoForge 1.21.1 seulement. Pas une garantie que tout mod fonctionne.
L'auteur déclare que Claude Code écrit l'essentiel du code, des tests et de la documentation.

## Alternatives
- Retromod : couvre aussi Fabric et Quilt, pour des mods peu intrusifs.
- Retrofit (Astryxx) : fait coopérer des mods 1.7.10 et 1.20.1 sans les porter sur un jeu moderne.
- Sinytra Connector : pour faire tourner des mods Fabric sur NeoForge.

## Pour toi
Ignorer pour le métier, c'est du jeu vidéo ; seul l'exemple d'un gros projet écrit avec un agent mérite un coup d'œil.

