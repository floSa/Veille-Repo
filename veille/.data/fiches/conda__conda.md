---
schema: 1
depot: conda/conda
source_readme_sha: c7bb6b818678a515
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: adopter
---

# conda/conda

> **Un gestionnaire de paquets et d'environnements** binaires multiplateforme, pour développeurs et scientifiques.

## Le problème
Des projets aux dépendances incompatibles, dont des bibliothèques C, se cassent les uns les autres sur la même machine.
pip seul ne gère pas ces binaires hors Python.

## Ce que ça fait vraiment
Installe, cherche et met à jour des paquets binaires, quel que soit leur langage.
Crée des environnements isolés, par liens durs quand c'est possible, donc peu coûteux en disque.
La ligne de commande (`conda/cli`) appelle les plugins, les passerelles réseau et fichiers et les utilitaires communs.
La construction de paquets passe par des recettes et `conda build`, avec publication sur anaconda.org.

## Comment c'est branché
```mermaid
flowchart TD
  main["conda main.py"] --> cli["conda cli"]
  shell["conda shell activate.py"] --> cli
  cli --> plug["conda plugins hookspec.py"]
  cli --> gate["conda gateways"]
  gate --> comm["conda common"]
  tests["tests cli env plugins"] --> cli
```

## Essayer
```bash
conda create --name ml-project pytorch
conda activate ml-project
conda list
conda deactivate
```

## Coût et pièges
Gratuit ; s'installe via Miniconda, Miniforge ou Anaconda Distribution. Une version très ancienne se met à jour par étapes.
La licence est annoncée BSD par le README mais non identifiée par GitHub : à vérifier, comme les conditions des canaux utilisés.

## Ce que ce n'est pas
Ce n'est pas la distribution Anaconda, qui ajoute des centaines de paquets et ses propres conditions.
Ce n'est pas un outil réservé à Python.

## Alternatives
Aucun gestionnaire concurrent n'est nommé dans le README.

## Pour toi
À adopter : les environnements avec dépendances natives (PyTorch, CUDA) sont le quotidien d'un profil data, et conda les isole proprement.

