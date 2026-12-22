---
schema: 1
depot: NikkelM/Hades-II-HadesBiomes
source_readme_sha: bdf37b0e9a68b7bb
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: payant
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# NikkelM/Hades-II-HadesBiomes

> **Mod pour Hades II** qui réintègre les quatre régions du premier jeu, pour joueurs PC.

## Le problème
Hades II ne permet pas de rejouer le trajet de Zagreus avec les armes et pouvoirs de Melinoë. Ce mod l'ajoute au jeu principal.

## Ce que ça fait vraiment
Ajoute Tartare, Asphodèle, Élysée et le Temple du Styx, avec leurs ennemis, boss, personnages, ressources, prophéties et cosmétiques. Une porte du Chaos apparaît au Carrefour. Les scripts Lua patchent le jeu et lisent des données extraites des fichiers d'origine. Des options de configuration permettent d'alléger la difficulté ou de faciliter le speedrun.

## Comment c'est branché
```mermaid
flowchart TD
  TS["thunderstore.toml"] --> MAIN["src/main.lua"]
  MAIN --> CFG["src/config.lua"]
  MAIN --> SCR["src/Scripts"]
  SCR --> GAME["src/Game"]
  LOV["src/lovely"] --> SCR
  CONT["data/Content"] --> SCR
  PKG["development/Packages"] --> CONT
```

## Essayer
Aucune commande documentée : installer r2modman, chercher « Zagreus' Journey » dans l'onglet Online, puis lancer avec « Start Modded ».

## Coût et pièges
Hades et Hades II doivent tous deux être installés, et environ 5,5 Go d'espace disque sont nécessaires. Les mods de Hades 1 doivent être désinstallés au préalable.

## Ce que ce n'est pas
Ce n'est pas un produit officiel : le projet est soutenu par Supergiant Games mais non affilié. Certaines options de triche déverrouillent du contenu de façon irréversible.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data / IA : c'est un mod de jeu, intéressant seulement comme exemple de chaîne de modification Lua.

