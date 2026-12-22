---
schema: 1
depot: melonDS-emu/melonDS
source_readme_sha: 6deb041b19a7dbfd
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# melonDS-emu/melonDS

> **Émulateur Nintendo DS**, avec un mode DSi, pour qui veut rejouer sur ordinateur.

## Le problème
Les jeux DS demandent la console d'origine. Un émulateur précis et rapide permet de les lancer sur une machine moderne.

## Ce que ça fait vraiment
Émule le cœur ARM et le GPU de la console dans `src`, avec un DSP (`src/teakra`) et un émetteur de code JIT (`src/dolphin`).
Une interface dans `src/frontend` gère l'affichage, et `src/net` ajoute le réseau local.
Un BIOS libre de remplacement (`freebios`) est fourni.
Le mode DSi et le rendu OpenGL sont annoncés comme à améliorer.

## Comment c'est branché
```mermaid
flowchart TD
  FRONT["src/frontend"] --> CORE["src coeur ARM et GPU"]
  FRONT --> NET["src/net LAN"]
  CORE --> TEAK["src/teakra DSP"]
  CORE --> JIT["src/dolphin JIT"]
  CORE --> GL["src/OpenGL_shaders"]
  FREE["freebios"] --> CORE
```

## Essayer
Aucune commande documentée dans le README : la compilation est décrite dans BUILD.md.

## Coût et pièges
Le démarrage du firmware exige un dump BIOS et firmware d'une DS ou DS Lite d'origine. Les dumps DSi ou 3DS du firmware ne démarrent pas, ils ne servent qu'au lancement direct des jeux.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de jeux ni de firmware. Le netplay est encore dans la liste des choses à faire.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet de rétro-jeu sans lien avec la data ou l'IA, sauf curiosité pour l'écriture d'un émulateur et d'un compilateur à la volée.

