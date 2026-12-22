---
schema: 1
depot: NVIDIA/cuda-quantum
source_readme_sha: a95b6331d1ff2f5d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# NVIDIA/cuda-quantum

> **Plateforme de programmation** hybride quantique-classique en C++ et Python, pour chercheurs en calcul quantique.

## Le problème
Coordonner processeurs quantiques, GPU et CPU dans un même programme est complexe.
Simuler des circuits sur CPU seul devient vite lent.

## Ce que ça fait vraiment
On écrit des noyaux en C++ ou Python, compilés par `nvq++`.
Le runtime les exécute sur des simulateurs CPU ou GPU, ou sur des backends matériels.
Un paquet de programmation au niveau impulsion existe en préversion de recherche, sans support produit.

## Comment c'est branché
```mermaid
flowchart TD
  PY["python/cudaq"] --> RT["runtime/cudaq"]
  NVQ["cudaq/tools nvq++"] --> LIB["cudaq/lib"]
  LIB --> RT
  RT --> SIM["runtime/nvqir"]
  RT --> COM["runtime/common"]
  TT["targettests"] --> NVQ
```

## Essayer
Aucune commande dans le README : l'installation est décrite dans la documentation CUDA-Q, des paquets de développement sont sur GitHub Container Registry, et `Building.md` couvre la compilation.

## Coût et pièges
Logiciel gratuit. Les backends GPU supposent un GPU NVIDIA, et l'accès à un QPU passe par un fournisseur.

## Ce que ce n'est pas
Pas un ordinateur quantique : sans matériel, on simule.
La partie impulsion peut changer ou disparaître sans préavis.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si le calcul quantique ou le machine learning quantique t'intéresse, sinon sans usage dans un pipeline ML courant.

