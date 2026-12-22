---
schema: 1
depot: satoshilabs/slips
source_readme_sha: f1e27d4da87d97ef
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# satoshilabs/slips

> **Spécifications techniques** de SatoshiLabs sur la dérivation de clés et les portefeuilles.

## Le problème
Certaines décisions de portefeuilles dépassent le périmètre des BIP et doivent être documentées pour rester compatibles.

## Ce que ça fait vraiment
Un fichier markdown par proposition, avec son statut : SLIP-0010 (dérivation de clés), SLIP-0039 (partage de secret de Shamir), SLIP-0044 (registre des monnaies), entre autres.
Des scripts vérifient vecteurs et registres.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md : index"] --> A["slip-0010.md"]
  R --> B["slip-0044.md"]
  A --> T["test.py"]
  A --> C["slip-0021.md"]
  S["slip-0039.md"] --> W["wordlist.txt"]
  K["check_slip44.py"] --> B
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, sous CC BY-SA 4.0. Plusieurs SLIP restent en brouillon : vérifier le statut avant implémentation.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque cryptographique ni un portefeuille.

## Alternatives
- Les BIP de Bitcoin : pour ce qui relève strictement de Bitcoin, d'après le README.

## Pour toi
À ignorer, sauf travail sur des portefeuilles ; le schéma de Shamir de SLIP-0039 reste une bonne lecture sur le partage de secrets.

