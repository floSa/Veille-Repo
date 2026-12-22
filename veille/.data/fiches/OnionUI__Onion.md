---
schema: 1
depot: OnionUI/Onion
source_readme_sha: 5fb07eae46195c74
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# OnionUI/Onion

> **Système enrichi pour consoles Miyoo Mini**, orienté émulation rétro, pour leurs possesseurs.

## Le problème
Le système d'origine de ces consoles offre peu de fonctions d'émulation et de personnalisation.

## Ce que ça fait vraiment
Fournit plus de 100 émulateurs, la sauvegarde et la reprise automatiques et des options de personnalisation.
Des applications embarquées (réglages, sélecteur de jeu, gestionnaire de paquets, horloge) sont compilées par le Makefile.
Un site publie la documentation versionnée.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> CM["src/common"]
  CM --> TW["src/tweaks"]
  CM --> GS["src/gameSwitcher"]
  CM --> PM["src/packageManager"]
  TW --> GFX["include/gfx"]
  PM --> CJ["include/cjson"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, GPL-3.0. Nécessite une console Miyoo Mini ou Mini+.

## Ce que ce n'est pas
Pas un système pour PC ou smartphone.
Le README ne décrit ni l'installation ni les jeux.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : firmware de console de loisir, sans rapport avec ton métier.

