---
schema: 1
depot: near/nearcore
source_readme_sha: 0429f337182445c0
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# near/nearcore

> **Nœud de référence** du protocole blockchain NEAR, destiné aux validateurs et développeurs du protocole.

## Le problème
Faire tourner ou faire évoluer le réseau NEAR demande une implémentation complète du protocole.
Sans elle, pas de validation ni de traitement des blocs.

## Ce que ça fait vraiment
Le dossier `nearcore` assemble le binaire `neard` à partir des crates chain, core et runtime.
Les blocs arrivent par le réseau, sont traités par la chaîne puis exécutés par le runtime et sa machine virtuelle.
La persistance est dans `core/store`, avec une API JSON-RPC.

## Comment c'est branché
```mermaid
flowchart TD
  N["nearcore/src"] --> C["chain/client"]
  NET["chain/network"] --> C
  C --> CH["chain/chain"]
  CH --> RT["runtime/runtime"]
  RT --> VM["runtime/near-vm-runner"]
  CH --> S["core/store"]
```

## Essayer
Aucune commande documentée dans le README : voir la documentation validateur.

## Coût et pièges
Licence GPL-3.0 ; un nœud demande du stockage et de la mémoire conséquents, chiffres non documentés ici (prérequis déduit).
Devenir validateur suppose une mise en jeu à vérifier dans la documentation.

## Ce que ce n'est pas
Ce n'est pas un SDK pour écrire des contrats : ceux-ci sont dans near-sdk-rs et near-sdk-js.

## Alternatives
- near/near-sdk-rs : pour écrire des contrats sans toucher au nœud.
- near/near-api-js : pour se connecter depuis une application.

## Pour toi
À ignorer : infrastructure blockchain sans rapport avec la data ou l'IA.

