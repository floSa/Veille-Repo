---
schema: 1
depot: FirmamentMC/Firmament
source_readme_sha: 00fe0cf1df08bb4b
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, licence copyleft]
verdict: ignorer
---

# FirmamentMC/Firmament

> **Mod Fabric** pour Minecraft destiné aux joueurs d'Hypixel SkyBlock : objets, recettes, stockage.

## Le problème
En jeu, on retrouve mal les objets, les recettes et le contenu de ses coffres.
Les joueurs veulent ces informations sans quitter la partie.

## Ce que ça fait vraiment
Liste de tous les objets SkyBlock et visionneuse de recettes d'artisanat et de forge.
Vue et superposition complète du stockage, points de passage vers les personnages.
Verrouillage d'emplacements, éditeur d'affichage et support de packs de textures.
Configuration par `/firm config` ou `/jarvis options`.

## Comment c'est branché
```mermaid
flowchart TD
LV["gradle/libs.versions.toml"] --> BG["build.gradle.kts"]
BG --> MAIN["src/main"]
COMPAT["src/compat"] --> MAIN
TP["src/texturePacks"] --> MAIN
TR["translations/en_us.json"] --> MAIN
WEB["web"] --> API["src/api"]
API --> MAIN
```

## Essayer
```bash
./gradlew :build
```

## Coût et pièges
Java 21 pour compiler ; Fabric API et Fabric Language Kotlin requis, plus REI, Architectury et Cloth Config pour la liste d'objets.
Licence surtout GPL-3.0-or-later, certaines ressources sous Creative Commons : vérifier fichier par fichier.

## Ce que ce n'est pas
Pas affilié à NotEnoughUpdates malgré l'historique.
La liste de fonctions n'est pas maintenue de façon exhaustive.

## Alternatives
- Skyblocker : mod SkyBlock très fourni, recommandé par le README en complément.
- DulkirMod-Fabric : mod SkyBlock polyvalent, également recommandé en complément.

## Pour toi
Ignorer, car c'est un mod de jeu sans usage professionnel data ou IA.

