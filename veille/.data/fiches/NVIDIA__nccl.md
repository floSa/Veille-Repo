---
schema: 1
depot: NVIDIA/nccl
source_readme_sha: d81efb277cb5113e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: adopter
---

# NVIDIA/nccl

> **Communications collectives entre GPU** pour l'entraînement et le calcul répartis.

## Le problème
Synchroniser des gradients entre plusieurs GPU et machines devient vite le goulot d'étranglement.

## Ce que ça fait vraiment
all-reduce, all-gather, reduce, broadcast, reduce-scatter et envois point à point.
Optimisé sur PCIe, NVLink, NVSwitch, InfiniBand et TCP/IP.
Fonctionne sur un nœud ou plusieurs, en un ou plusieurs processus.

## Comment c'est branché
```mermaid
flowchart TD
  api["core.h"] --> enq["enqueue.cc"]
  enq --> topo["graph/search.cc"]
  enq --> sched["task_sched.cc"]
  sched --> coll["collectives.cc"]
  coll --> kern["prims_simple.h"]
  enq --> trans["transport.cc"]
  trans --> net["transport/net.cc"]
```

## Essayer
```bash
make -j src.build
git clone https://github.com/NVIDIA/nccl-tests.git
./build/all_reduce_perf -b 8 -e 256M -f 2 -g <ngpus>
```

## Coût et pièges
GPU NVIDIA et CUDA obligatoires. Des builds officiels évitent la compilation ; licence à lire.

## Ce que ce n'est pas
Ce n'est pas un framework d'entraînement distribué.
Les tests de performance vivent dans un dépôt séparé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter dès que tu entraînes sur plusieurs GPU NVIDIA : savoir le mesurer avec nccl-tests aide à diagnostiquer un cluster lent.

