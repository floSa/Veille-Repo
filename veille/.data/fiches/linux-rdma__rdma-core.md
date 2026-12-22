---
schema: 1
depot: linux-rdma/rdma-core
source_readme_sha: c7b86fa22bccb3cc
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# linux-rdma/rdma-core

> Bibliothèques et démons utilisateur du sous-système InfiniBand/RDMA du noyau Linux.

## Le problème
Les cartes RDMA exposent des interfaces noyau bas niveau.
Sans ces bibliothèques, une application ne peut pas les exploiter.

## Ce que ça fait vraiment
Fournit libibverbs, librdmacm et libibumad, avec les pilotes utilisateur sous providers/ (mlx5, efa, bnxt_re, hns, etc.).
Ajoute des démons : srp_daemon, iwpmd, ibacm.
Permet aussi de monter un RDMA logiciel avec rdma_rxe ou siw sur une interface Ethernet.

## Comment c'est branché
```mermaid
flowchart TD
  KH["kernel-headers/rdma"] --> VB["libibverbs"]
  VB --> MLX["providers/mlx5"]
  VB --> EFA["providers/efa"]
  CM["librdmacm"] --> VB
  ACM["ibacm"] --> CM
  PYV["pyverbs"] --> VB
```

## Essayer
```bash
bash build.sh
modprobe <DRIVER>
rdma link add <NAME> type <TYPE> netdev <DEVICE>
```

## Coût et pièges
Dépendances de compilation à installer (cmake, libnl, libudev, ninja). Le build rapide s'exécute sur place et ne s'installe pas.
Il faut un iproute2 assez récent pour `rdma link add`.

## Ce que ce n'est pas
Pas les pilotes noyau : seule la partie utilisateur.
Sans matériel RDMA, rxe et siw émulent sans les gains matériels.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : utile si tu exploites un cluster GPU interconnecté en RDMA, sinon les paquets de ta distribution suffisent.

