---
schema: 1
depot: mrxenginner/reVC
source_readme_sha: 510058e96b521d06
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# mrxenginner/reVC

> **Code de GTA Vice City** reconstitué par rétro-ingénierie, portable sur plusieurs systèmes.

## Le problème
Le jeu original tourne mal sur les systèmes et écrans actuels, et son code est fermé.

## Ce que ça fait vraiment
Se compile pour Windows, Linux, macOS, FreeBSD et Android, avec rendu librw ou RenderWare.
Corrige des bugs, ajoute écran large, manettes XInput et menu de débogage.

## Comment c'est branché
```mermaid
flowchart TD
  core["src/core"] --> ctrl["src/control"]
  core --> rend["src/renderer"]
  core --> aud["src/audio"]
  prem["premake5.lua"] --> core
  gf["gamefiles"] --> core
```

## Essayer
```bash
git clone --recursive -b miami https://github.com/mrxenginner/reVC.git reVC
```

## Coût et pièges
Il faut posséder GTA Vice City. Les mods à base de dll, asi ou CLEO ne fonctionnent pas.

## Ce que ce n'est pas
Pas le jeu complet ni un produit autorisé par l'éditeur : le statut juridique est à vérifier.

## Alternatives
- Aucune citée comme remplaçante dans le README.

## Pour toi
Ignorer : curiosité de rétro-ingénierie, avec un risque juridique et aucun usage data.

