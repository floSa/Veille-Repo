---
schema: 1
depot: GRAnimated/MinecraftLCE
source_readme_sha: ae3e0b6d79d63f25
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# GRAnimated/MinecraftLCE

> **Décompilation en cours** de Minecraft Nintendo Switch Edition v1.0.17, pour passionnés de rétro-ingénierie.

## Le problème
Le code de la Legacy Console Edition, abandonnée, n'est pas disponible.

## Ce que ça fait vraiment
Reconstruit des sources C++ visant à correspondre au binaire d'origine, compilées avec Clang.
Porte les symboles depuis la version Wii U à l'aide de scripts IDA et Ghidra.
Ne fournit aucun asset : on ne peut pas jouer avec.

## Comment c'est branché
```mermaid
flowchart TD
  T2["tools/ida"] --> D1["data_symbols.csv"]
  D1 --> W["src/Minecraft.World"]
  C["src/Minecraft.Client"] --> W
  C --> J["4JLibraries_Source"]
  B["tools/build.py"] --> TC["ToolchainNX64.cmake"]
  TC --> C
```

## Essayer
Aucune commande dans le README, qui renvoie vers `BUILDING.md`.

## Coût et pièges
Il faut extraire soi-même le binaire `main` de la version v1.0.17. Aucune licence déclarée, et le code dérive d'un jeu propriétaire.

## Ce que ce n'est pas
Pas un jeu jouable ni un projet terminé. Les mappings officiels de la Java Edition sont exclus. Des projets non clean-room ont déjà été retirés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : sans rapport avec la data, et juridiquement fragile à réutiliser.

