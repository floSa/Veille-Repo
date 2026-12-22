---
schema: 1
depot: sigp/lighthouse
source_readme_sha: 9be6013fcf44b68c
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# sigp/lighthouse

> Client de consensus Ethereum écrit en Rust, pour opérateurs de nœuds et validateurs.

## Le problème
Participer à la preuve d'enjeu d'Ethereum demande un client qui suit et applique les règles de consensus.

## Ce que ça fait vraiment
Le nœud beacon synchronise la chaîne par le réseau, la stocke et applique les règles de consensus.
Un client validateur séparé signe les attestations en BLS.
Expose une API HTTP, avec un slasher et des outils annexes (comptes, nœud d'amorçage).
Revues de sécurité externes et fuzzing sont annoncés.

## Comment c'est branché
```mermaid
flowchart TD
  M["lighthouse/src/main.rs"] --> BC["beacon_chain"]
  M --> VC["validator_client"]
  BC --> NET["network"]
  BC --> ST["store"]
  BC --> SP["state_processing"]
  VC --> BLS["crypto/bls"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au Lighthouse Book.

## Coût et pièges
Logiciel gratuit, mais valider engage des fonds en dépôt et une machine disponible en continu.
La branche `stable` convient à l'usage courant ; `unstable` sert au développement.

## Ce que ce n'est pas
Pas un portefeuille ni un client d'exécution : il ne couvre que la couche de consensus.
Ce n'est pas un outil d'analyse de données de chaîne.

## Alternatives
Aucun autre client nommé dans le README.

## Pour toi
À ignorer hors projet blockchain : infrastructure spécialisée, sans passerelle vers la data ou l'IA.

