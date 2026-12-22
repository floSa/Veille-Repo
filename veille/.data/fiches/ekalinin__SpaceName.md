---
schema: 1
depot: ekalinin/SpaceName
source_readme_sha: 1d912b88e86bfba9
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# ekalinin/SpaceName

> **Spoon Hammerspoon** qui nomme les bureaux macOS dans la barre de menus et les commute.

## Le problème
macOS ne permet pas de nommer les espaces ni de retrouver les fenêtres après un redémarrage.

## Ce que ça fait vraiment
Affiche le nom ou numéro de l'espace, avec changement par menu ou raccourci.
Sauvegarde et restaure les positions de toutes les fenêtres sur tous les écrans.
Tout tient dans `init.lua`, avec un test sur une API simulée.

## Comment c'est branché
```mermaid
flowchart TD
  RM["README.md"] --> IL["init.lua"]
  MK["Makefile"] --> TL["tests/test.lua"]
  TL --> IL
  IL --> HS["API hs Hammerspoon"]
  IL --> JS["SpaceName.windows.json"]
```

## Essayer
```bash
git clone https://github.com/ekalinin/SpaceName.git ~/.hammerspoon/Spoons/SpaceName.spoon
make test
```

## Coût et pièges
Il faut Hammerspoon, et LuaJIT pour le test. Les changements passent par Mission Control : ne pas toucher clavier ni souris pendant la sauvegarde.

## Ce que ce n'est pas
Ne fonctionne que sur macOS.
Les fenêtres restent sur leur espace ; les espaces plein écran sont ignorés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu travailles sur Mac avec plusieurs bureaux par projet ; sinon rien à en tirer.

