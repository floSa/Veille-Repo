---
schema: 1
depot: esnet/iperf
source_readme_sha: c15897be6f15df4e
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: adopter
---

# esnet/iperf

> **Mesure de bande passante TCP, UDP et SCTP entre deux machines, par ESnet.**

## Le problème
Quand un transfert est lent, on ne sait pas si c'est le réseau, le disque ou l'application.
Il faut mesurer le débit maximal atteignable.

## Ce que ça fait vraiment
Un serveur et un client échangent du trafic puis rapportent débit, pertes et autres paramètres.
Sortie JSON optionnelle, mode zéro copie, affinité CPU.
Existe aussi en bibliothèque (`libiperf`).

## Comment c'est branché
```mermaid
flowchart TD
  CLI["src/main.c"] --> API["iperf_api.c"]
  API --> C["iperf_client_api.c"]
  API --> S["iperf_server_api.c"]
  API --> TCP["iperf_tcp.c"]
  API --> UDP["iperf_udp.c"]
  API --> JSON["cjson.c"]
  API --> AUTH["iperf_auth.c"]
```

## Essayer
```bash
git clone https://github.com/esnet/iperf.git
./configure; make; make install
```

## Coût et pièges
Sature le lien testé : à lancer hors heures de charge.
Seuls Ubuntu, FreeBSD et macOS sont officiellement pris en charge ; licence BSD à trois clauses annoncée.

## Ce que ce n'est pas
Pas compatible avec iperf 2.
Pas un outil de supervision continue.

## Alternatives
Aucun dépôt cité ; iperf2, nuttcp et netperf sont mentionnés comme outils voisins.

## Pour toi
À adopter pour diagnostiquer les transferts lents entre stockage et nœuds de calcul : sortie JSON facile à archiver.

