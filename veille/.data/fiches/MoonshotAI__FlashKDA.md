---
schema: 1
depot: MoonshotAI/FlashKDA
source_readme_sha: fc56ca9a3cd1786d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [GPU, version de Python]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# MoonshotAI/FlashKDA

> **Des noyaux CUDA pour calculer la Kimi Delta Attention, destinés aux ingénieurs de modèles.**

## Le problème
Sans noyau dédié, la couche KDA passe par le chemin Triton de flash-linear-attention, moins spécialisé.
L'attention récurrente coûte alors du temps GPU.

## Ce que ça fait vraiment
Fournit `flash_kda.fwd`, adossé à deux noyaux CUDA bâtis sur CUTLASS.
S'active automatiquement comme backend de `chunk_kda` dans flash-linear-attention 0.5.0 ou plus.
Gère les états récurrents et les lots à longueurs variables (`cu_seqlens`).
Les tests comparent le résultat à une référence torch.

## Comment c'est branché
```mermaid
flowchart TD
  P1["flash_kda/__init__.py"] --> C1["csrc/flash_kda.cpp"]
  P2["setup.py"] --> C1
  C1 --> C3["smxx/fwd_launch.cu"]
  C3 --> C4["smxx/fwd_kernel1.cuh"]
  C3 --> C5["smxx/fwd_kernel2.cuh"]
  T1["tests/test_fwd.py"] --> P1
  T1 --> T2["tests/torch_ref.py"]
```

## Essayer
```bash
git clone https://github.com/MoonshotAI/FlashKDA.git flash-kda
cd flash-kda
git submodule update --init --recursive
pip install -v --no-build-isolation .
pip install -U flash-linear-attention
bash tests/test.sh
```

## Coût et pièges
GPU SM90 ou plus, CUDA 12.9+, PyTorch 2.4+ et compilation locale.
Pour l'instant `K = V = 128` obligatoirement, et l'appel se fait sous `torch.inference_mode()`.

## Ce que ce n'est pas
Ce n'est pas un noyau d'entraînement : seul le passage avant est documenté.
Il ne tourne pas sur les GPU antérieurs à SM90 ; `FLA_FLASH_KDA=0` revient à Triton.

## Alternatives
- fla-org/flash-linear-attention : chemin Triton, sans compiler de noyau CUDA.

## Pour toi
À surveiller si tu sers des modèles à KDA sur H100 ou plus récent, sinon le matériel te le rend inutilisable.

