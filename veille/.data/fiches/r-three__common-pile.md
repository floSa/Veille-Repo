---
schema: 1
depot: r-three/common-pile
source_readme_sha: ed568e8ca203c652
ecrite_le: 2026-12-22
nature: dataset
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# r-three/common-pile

> **Code de préparation** d'un corpus d'entraînement à licences ouvertes, pour qui entraîne des LLM.

## Le problème
Les corpus de pré-entraînement mélangent souvent des textes aux droits incertains.
Refaire la collecte et le nettoyage source par source est long.

## Ce que ça fait vraiment
Un dossier par source dans `sources/` télécharge et convertit au format Dolma.
Le paquet `common_pile` fournit collecte, écriture et gestion des licences.
`filtering/` étiquette, déduplique et mélange les données, avant l'entraînement du tokenizer.
Les données et modèles sont sur Hugging Face.

## Comment c'est branché
```mermaid
flowchart TD
  A["sources/gutenberg, wiki, arxiv"] --> B["common_pile/write.py"]
  C["common_pile/scrape.py"] --> A
  D["common_pile/licenses.py"] --> B
  B --> E["filtering/custom_taggers"]
  E --> F["global_dedupe.json"]
  F --> G["filtering/mixer_configs"]
  G --> H["tokenizer/train.py"]
```

## Essayer
```bash
pip install -r requirements.txt
pip install -e .
```

## Coût et pièges
Gratuit, mais rejouer la collecte demande beaucoup de disque et de calcul (volumes non documentés).
Pandoc peut devoir être installé à la main.

## Ce que ce n'est pas
Ce n'est pas le corpus lui-même : il est sur Hugging Face.
La licence MIT couvre le code, pas les textes, qui ont leurs propres licences.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : un exemple concret de pipeline de données propre en droits pour entraîner un LLM, réutilisable par morceaux.

