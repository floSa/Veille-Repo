---
schema: 1
depot: LibreDWG/libredwg
source_readme_sha: e98369952f4a7b8d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: surveiller
---

# LibreDWG/libredwg

> **Bibliothèque C** libre qui lit et écrit les fichiers DWG d'AutoCAD, pour développeurs CAO.

## Le problème
Le DWG est un format propriétaire. Sans AutoCAD ni bibliothèque dédiée, les plans restent illisibles pour un programme.

## Ce que ça fait vraiment
Le décodeur lit toutes les versions, certains objets R2010+ avancés étant sautés.
L'écriture est limitée : R2007 n'est pas couvert et R2010-R2018 produit des erreurs CRC.
Des programmes convertissent vers DXF, JSON, GeoJSON, SVG ou PostScript et cherchent du texte (dwggrep).
Des liaisons Python et Perl sont générées par SWIG.

## Comment c'est branché
```mermaid
flowchart TD
  API["include/dwg.h"] --> SRC["src décodeur et encodeur"]
  OBJ["include/dwg_api.h"] --> SRC
  SRC --> CP["src/codepages"]
  PG["programs dwg2dxf et dwgread"] --> API
  BD["bindings Perl et Python"] --> OBJ
  T["test/unit-testing"] --> SRC
```

## Essayer
```bash
sh ./autogen.sh
./configure
make
make check
sudo make install
```

## Coût et pièges
Gratuit ; compilateur C99, autotools et libtool requis. La GPLv3 contamine tout logiciel distribué qui la lie.

## Ce que ce n'est pas
Pas un remplacement d'AutoCAD ni une conversion sans perte : DWG vers DXF couvre environ 90 %, DXF vers DWG 80 % et seulement en r2000. La sortie SVG est en 2D et partielle.

## Alternatives
Aucune vraiment recommandée ; LibDWG, dont il est un fork, est la seule citée.

## Pour toi
À garder sous la main si un projet doit extraire des données de plans industriels vers JSON ou GeoJSON ; sinon hors périmètre, et la GPL est à vérifier avant intégration.

