---
schema: 1
depot: Biohub/esm
source_readme_sha: c4eacae9f367f1f9
ecrite_le: 2026-12-22
nature: modèle
deploiement: pip
prerequis: [GPU, version de Python, beaucoup de RAM]
cout: freemium
maturite: utilisable
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# Biohub/esm

> **Modèles de langage de protéines** et de prédiction de structure, pour chercheurs en biologie computationnelle.

## Le problème
Prédire la structure et la fonction de protéines ou concevoir des liants coûte cher en expérimentation.

## Ce que ça fait vraiment
ESMC produit des représentations de séquences ; ESMFold2 prédit des structures tout-atome, avec ADN et ligands.
Des autoencodeurs clairsemés rendent les représentations interprétables.
Exécution locale via Hugging Face ou distante via l'API Biohub, avec traitement par lots.
La comparaison à AlphaFold3 vient des auteurs.

## Comment c'est branché
```mermaid
flowchart TD
  tok["esm/tokenization"] --> esmc["esmc/model.py"]
  lay["esm/layers"] --> esmc
  esmc --> fold["esmfold2/model.py"]
  hub["hub.py / pretrained.py"] --> esmc
  sdk["esm/sdk/forge.py"] --> esm3["esm3.py"]
  cb["cookbook/tutorials"] --> sdk
```

## Essayer
```bash
pip install esm
pip install esm --index-url https://download.pytorch.org/whl/cpu --extra-index-url https://pypi.org/simple
```

## Coût et pièges
Environ 5,6 Go installés ; les exemples ciblent CUDA avec un modèle de 6 milliards de paramètres.
L'API distante demande un jeton ; des garde-fous filtrent les pathogènes et une politique d'usage s'applique.

## Ce que ce n'est pas
Pas une preuve expérimentale : les prédictions restent à valider.
La licence n'est pas reconnue par GitHub : la lire avant usage commercial.

## Alternatives
- Hugging Face Transformers : mêmes modèles dans un écosystème familier, pour expérimenter et comparer.

## Pour toi
À surveiller, et à essayer si tu touches à la biologie : c'est un cas concret d'inférence, d'interprétabilité et de service par lots.

