---
schema: 1
depot: google/flatbuffers
source_readme_sha: 17dced9b5a283798
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# google/flatbuffers

> **Format de sérialisation** lisible sans désérialisation, pour développeurs sensibles à la mémoire.

## Le problème
Parser un message entier pour lire un champ coûte du temps et de la mémoire.

## Ce que ça fait vraiment
On décrit les données dans un schéma `.fbs`, puis `flatc` génère le code par langage.
Les champs se lisent directement dans le tampon.
La compatibilité ascendante et descendante est assurée entre versions de schéma et langages.

## Comment c'est branché
```mermaid
flowchart TD
  S["schéma .fbs"] --> C["src - flatc"]
  C --> CPP["include/flatbuffers"]
  C --> PY["python/flatbuffers"]
  C --> R["rust/flatbuffers"]
  C --> J["java/src"]
  G["goldens"] --> C
```

## Essayer
```bash
cmake -G "Unix Makefiles"
make -j
./flatc --cpp --rust monster.fbs
```

## Coût et pièges
Gratuit, mais `flatc` se compile. Les numéros de version sont des dates, pas du SemVer.

## Ce que ce n'est pas
Pas un format tabulaire ni analytique.
L'écriture via builder est moins ergonomique que du JSON.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile pour des messages d'inférence à faible latence, Parquet restant le choix pour les données.

