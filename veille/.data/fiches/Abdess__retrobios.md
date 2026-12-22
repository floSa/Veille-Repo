---
schema: 1
depot: Abdess/retrobios
source_readme_sha: 97419cc6a845c3d0
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# Abdess/retrobios

> **Collection de BIOS et firmwares pour plateformes d'émulation, avec installeur et vérification.**

## Le problème
Les émulateurs exigent des fichiers BIOS précis, difficiles à réunir et à vérifier.

## Ce que ça fait vraiment
Des scripts Python relient les fichiers aux émulateurs en lisant leur code source.
Construit des packs par plateforme avec empreintes et analyse des manques.
Un installeur détecte la configuration et télécharge les fichiers manquants.

## Comment c'est branché
```mermaid
flowchart TD
  SCR["scripts/scraper"] --> EMU["emulators"]
  EMU --> RES["scripts/resolve"]
  BIOS["bios"] --> RES
  RES --> PCK["scripts/packs"]
  PCK --> INST["install.py"]
  SITE["scripts/sitegen"] --> WEB["website"]
```

## Essayer
```bash
git clone --depth 1 https://github.com/Abdess/retrobios.git
python scripts/verify.py --all
python scripts/generate_pack.py --platform retroarch --output-dir dist/
```

## Coût et pièges
Clone de plus de 7,7 Go ; Python 3.9 et `pyyaml`. Licence à vérifier.
Le README ne documente pas le droit de redistribuer ces BIOS, et propose un `curl | sh` à relire avant usage.

## Ce que ce n'est pas
Pas un émulateur, et la collection n'est pas complète.
Les empreintes ne prouvent pas la provenance des dumps.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : risque de droits d'auteur sur les fichiers ; seule la chaîne de vérification par empreintes peut inspirer un contrôle de jeu de données.

