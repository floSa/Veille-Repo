---
schema: 1
depot: PunishXIV/Splatoon
source_readme_sha: 72ad84f7f44dc904
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: payant
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, licence à clauses commerciales]
verdict: ignorer
---

# PunishXIV/Splatoon

> **Plugin Dalamud** qui affiche repères et déclencheurs à l'écran pour les joueurs de FFXIV.

## Le problème
Certains mécanismes de combat sont difficiles à percevoir, notamment pour des joueurs ayant des limitations.

## Ce que ça fait vraiment
Place des repères de formes et couleurs variées, avec conditions d'affichage.
Lit les données de jeu en mémoire, compile des scripts à la volée et expose une API Web.
Aucun préréglage installé par défaut ; les scripts officiels se mettent à jour seuls.

## Comment c'est branché
```mermaid
flowchart TD
  mem["Splatoon/Memory"] --> struct["Splatoon/Structures"]
  struct --> gui["Splatoon/Gui"]
  duties["SplatoonScripts/Duties"] --> scripting["SplatoonScripting"]
  scripting --> gui
  presets["Presets/"] --> ser["Serializables"]
  ser --> gui
```

## Essayer
```bash
# dans le chat du jeu, après ajout du dépôt https://love.puni.sh/ment.json
/xlsettings
/xlplugins
```

## Coût et pièges
Il faut FFXIV, FFXIVQuickLauncher et Dalamud. Usage commercial interdit selon le README.
Les outils tiers peuvent contrevenir aux règles du jeu ; le README déconseille de diffuser son écran.

## Ce que ce n'est pas
Pas un produit officiel du jeu.
Pas un outil invisible pour autrui garanti sans conséquence sur le compte.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : assistance de jeu vidéo, sans lien avec la data ou l'IA.

