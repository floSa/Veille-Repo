---
schema: 1
depot: hannibal002/SkyHanni
source_readme_sha: c2c3a912a21f3867
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# hannibal002/SkyHanni

> Mod Fabric ajoutant aides visuelles et rappels au mode Hypixel SkyBlock de Minecraft.

## Le problème
Hypixel SkyBlock affiche beaucoup d'informations difficiles à suivre en jeu.

## Ce que ça fait vraiment
Ajoute des interfaces d'information, des rappels dans le chat et la mise en évidence d'objets et de créatures.
Personnalise tableau de score, liste des joueurs et chat.
Le code Kotlin se compile pour plusieurs versions de Minecraft.

## Comment c'est branché
```mermaid
flowchart TD
  BSR["buildSrc"] --> BG["build.gradle.kts"]
  BG --> SC["stonecutter.gradle.kts"]
  SC --> VR["versions/"]
  BG --> MN["src/main"]
  TS["src/test"] --> MN
  DT["detekt/"] --> MN
```

## Essayer
Aucune commande documentée : suivre le guide d'installation, puis taper `/sh` en jeu.

## Coût et pièges
Minecraft avec Fabric et un compte sur le serveur Hypixel.

## Ce que ce n'est pas
Ce n'est pas un mod pour le Minecraft classique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : confort de jeu, sans usage professionnel.

