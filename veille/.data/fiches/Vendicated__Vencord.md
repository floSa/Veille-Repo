---
schema: 1
depot: Vendicated/Vencord
source_readme_sha: 3630e0b9dd7bc479
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Vendicated/Vencord

> **Modification du client** Discord avec plugins et thèmes, contraire à ses conditions d'utilisation.

## Le problème
Le client Discord officiel ne se personnalise pas.

## Ce que ça fait vraiment
Injecte du code dans le client ou le navigateur, avec plus de cent plugins intégrés et un éditeur CSS.
Bloque l'analytique et les rapports de plantage de Discord.
Synchronisation facultative des réglages.

## Comment c'est branché
```mermaid
flowchart TD
  ENT["Vencord.ts"] --> PL["src/plugins"]
  PL --> API["src/api"]
  PL --> UT["src/utils"]
  MN["src/main"] --> NAT["VencordNative.ts"]
  BR["browser"] --> ENT
```

## Essayer
Aucune commande documentée ; téléchargement sur vencord.dev.

## Coût et pièges
Compte Discord requis. Les modifications du client violent les conditions d'utilisation : risque de désactivation du compte.

## Ce que ce n'est pas
Pas un produit affilié à Discord.
Pas sans risque pour un compte important.

## Alternatives
Aucune nommée comme alternative dans le README.

## Pour toi
À ignorer : personnalisation de messagerie avec risque sur le compte, sans lien avec ton métier.

