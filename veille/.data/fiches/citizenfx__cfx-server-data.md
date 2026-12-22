---
schema: 1
depot: citizenfx/cfx-server-data
source_readme_sha: b666f439597df5d1
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# citizenfx/cfx-server-data

> **Ressources de base** officielles pour un serveur FiveM ou RedM.

## Le problème
Un serveur de jeu neuf a besoin de ressources minimales : cartes, apparition des joueurs et modes de jeu.

## Ce que ça fait vraiment
Chaque dossier est une ressource avec son `fxmanifest.lua`. `mapmanager` charge cartes et modes, `spawnmanager` place les joueurs et `baseevents` émet les événements de jeu.

## Comment c'est branché
```mermaid
flowchart TD
  map["mapmanager"] --> cartes["fivem-map-hipster"]
  map --> mode["basic-gamemode"]
  mode --> spawn["spawnmanager"]
  base["baseevents"] --> mode
  money["money-fountain"] --> data["player-data"]
```

## Essayer
```bash
git submodule add https://github.com/citizenfx/cfx-server-data.git vendor/server-data
ln -s ../vendor/server-data/resources/ 'resources/[base]/'
```

## Coût et pièges
Aucune licence déclarée. Le README annonce le dépôt comme finalisé et non modifiable ; cloner avec git plutôt que télécharger le ZIP.

## Ce que ce n'est pas
Ce n'est pas le serveur FiveM lui-même, ni un projet qui accepte encore activement des contributions.

## Alternatives
citizenfx/fivem : destination annoncée des parties utiles de ce dépôt.

## Pour toi
À ignorer : ressources de serveur de jeu figées, sans intérêt data.

