---
schema: 1
depot: wopss/RED4ext
source_readme_sha: aa2bc8a049d7388a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# wopss/RED4ext

> **Extenseur de scripts pour le moteur de Cyberpunk 2077, destiné aux moddeurs.**

## Le problème
Le moteur REDengine 4 n'expose pas tout ce qu'un mod veut modifier.
Chaque mod devrait sinon gérer ses propres injections.

## Ce que ça fait vraiment
Un chargeur se fait passer pour `winmm.dll` et charge la DLL principale dans le jeu.
Celle-ci pose des hooks Detours, gère les greffons et la compilation des scripts Redscript.
Le SDK des types rétro-ingéniérés est dans un dépôt séparé.

## Comment c'est branché
```mermaid
flowchart TD
  WIN["Proxies/winmm.cpp"] --> LM["loader/Main.cpp"]
  LM --> APP["dll/App.cpp"]
  APP --> ST["States"]
  ST --> SYS["Hooking et Plugin"]
  SYS --> H2["LoadScripts.cpp"]
  H2 --> SCS["ScriptCompilerSettings.cpp"]
```

## Essayer
Aucune commande dans le README ; voir les instructions d'installation et `BUILDING.md`.

## Coût et pièges
Il faut posséder Cyberpunk 2077.
Une mise à jour du jeu peut casser les hooks, et les greffons tiers s'exécutent avec les droits du jeu.

## Ce que ce n'est pas
Pas un mod en soi : il ne change rien sans greffons.

## Alternatives
Aucune nommée dans le README ; Script Hook V est cité comme équivalent pour un autre jeu.

## Pour toi
À ignorer : modding de jeu, sans lien avec tes sujets.

