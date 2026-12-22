---
schema: 1
depot: IrineSistiana/mosdns
source_readme_sha: 7a29a475c5086470
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# IrineSistiana/mosdns

> **Serveur DNS programmable en Go**, assemblé par plugins pour les administrateurs de réseau.

## Le problème
Un résolveur classique applique mal des règles fines de filtrage et de routage des requêtes. Le README ne le formule pas.

## Ce que ça fait vraiment
D'après le code : serveurs UDP, TCP, DoH et QUIC, chaîne de règles par plugins, cache, puis relais vers des résolveurs amont.
Le README, en chinois, renvoie au wiki, aux versions et à une image Docker.

## Comment c'est branché
```mermaid
flowchart TD
  MA["main.go"] --> CM["coremain/run.go"]
  CM --> UDP["udp_server et tcp_server"]
  UDP --> ENT["entry_handler.go"]
  ENT --> SEQ["sequence/sequence.go"]
  SEQ --> CA["cache/cache.go"]
  SEQ --> FW["forward/forward.go"]
  FW --> UP["pkg/upstream"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, binaire précompilé ou image Docker. La configuration n'est décrite que dans le wiki, en chinois d'après le README. Licence GPL-3.0.

## Ce que ce n'est pas
Pas un bloqueur clé en main : tout le comportement dépend de la configuration à écrire. Le README ne permet pas d'en juger les limites.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf besoin réseau précis : le DNS programmable ne touche ni la donnée ni le MLOps, et la documentation est en chinois.

