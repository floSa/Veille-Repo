---
schema: 1
depot: bitcoinbook/bitcoinbook
source_readme_sha: 82e2d231064c9902
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# bitcoinbook/bitcoinbook

> **Texte complet** du livre Mastering Bitcoin en trois éditions, pour développeurs curieux du protocole.

## Le problème
Comprendre Bitcoin à partir de billets épars laisse des trous sur les clés, les transactions et le minage.

## Ce que ça fait vraiment
Il réunit les sources asciidoc du livre publié par O'Reilly, assemblées par `book.adoc`.
Le contenu va des bases du protocole au réseau, à la chaîne de blocs et au minage, avec des scripts Python et des figures.
La lecture se fait en ligne chapitre par chapitre depuis `BOOK.md`.

## Comment c'est branché
```mermaid
flowchart TD
  B["book.adoc"] --> C1["ch01 et ch02"]
  B --> C4["ch04 à ch06 clés et transactions"]
  B --> C10["ch10 à ch12 réseau et minage"]
  PY["rpc_block.py"] --> C4
  DT["taproot1.dot"] --> C10
  A["atlas.json et theme/"] --> B
```

## Essayer
Aucune commande documentée : ouvrir `BOOK.md` dans le navigateur.

## Coût et pièges
Gratuit à lire. Les licences varient selon l'édition : voir LICENSE avant toute reproduction.
Certains liens internes ne fonctionnent pas sur GitHub.

## Ce que ce n'est pas
Pas un logiciel ni une bibliothèque Bitcoin.
Le README ne documente pas d'édition PDF librement distribuée.

## Alternatives
non documenté

## Pour toi
À ignorer : ouvrage de référence sur la cryptomonnaie, sans lien avec la data ou le MLOps hors curiosité cryptographique.

