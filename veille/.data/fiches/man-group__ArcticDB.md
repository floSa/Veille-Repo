---
schema: 1
depot: man-group/ArcticDB
source_readme_sha: a61475de9755923a
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: pip
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: surveiller
---

# man-group/ArcticDB

> Base de données DataFrame sans serveur pour Python, stockée sur S3 ou LMDB, pensée pour les séries temporelles.

## Le problème
Stocker et interroger des DataFrames pandas très volumineux (milliards de lignes) sans monter un serveur de base de données.

## Ce que ça fait vraiment
Lit et écrit des DataFrames pandas, tableaux NumPy et types natifs vers S3, LMDB ou Azure Blob, via un moteur C++. Versionne les données (retour dans le temps, snapshots), accepte un schéma libre et filtre ou agrège avec une syntaxe proche de pandas. Chaque symbole est indépendant.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Pandas / NumPy"] --> B["API Python arcticdb"]
  B --> C["Moteur C++ (compression)"]
  C --> D["S3"]
  C --> E["LMDB"]
  C --> F["Azure Blob"]
```

## Essayer
```bash
pip install arcticdb
# ou
conda install -c conda-forge arcticdb
```
```python
import arcticdb as adb
ac = adb.Arctic("lmdb:///<path>")
ac.create_library('travel_data')
lib = ac['travel_data']
lib.write("my_data", df)
data = lib.read("my_data")
```

## Coût et pièges
Le README dit que l'usage en production, commercial ou comme service de base de données, exige une licence payante d'ArcticDB Limited. Licence non identifiée par GitHub : à lire avant tout usage. 394 issues ouvertes.

## Ce que ce n'est pas
Pas un serveur : tout est côté client. Pas une base SQL générique. Le moteur est gratuit pour tester, pas pour la production.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : très bon fit pour des séries temporelles pandas, mais la licence payante en production impose de trancher avec l'éditeur avant de bâtir dessus.

