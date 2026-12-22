---
schema: 1
depot: GaloisInc/llvm-pretty
source_readme_sha: 9865ec55dad69420
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# GaloisInc/llvm-pretty

> **Bibliothèque Haskell** pour construire un AST LLVM et l'écrire en assembleur, pour auteurs de compilateurs.

## Le problème
Produire de l'assembleur LLVM par concaténation de chaînes est fragile.
Il faut une représentation typée et un afficheur adapté aux versions.

## Ce que ça fait vraiment
Offre une interface monadique pour définir et appeler des fonctions.
Couvre presque tout ce qu'on peut faire avec un AST LLVM.
Ne lit pas le bitcode : cette partie est dans llvm-pretty-bc-parser.

## Comment c'est branché
```mermaid
flowchart TD
  EX["examples/Factorial.hs"] --> LLVM["src/Text/LLVM.hs"]
  LLVM --> AST["src/Text/LLVM/AST.hs"]
  CMB["Combine.hs"] --> AST
  AST --> PP["src/Text/LLVM/PP.hs"]
  TRI["Triple/Print.hs"] --> PP
  TM["test/Main.hs"] --> PP
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Nécessite un environnement Haskell. Certains AST valides ne sont pas relisibles par llvm-pretty-bc-parser.

## Ce que ce n'est pas
Ce n'est pas un parseur LLVM.
Ce n'est pas un lien natif vers les bibliothèques LLVM ni un compilateur.

## Alternatives
- GaloisInc/llvm-pretty-bc-parser : complément à utiliser pour lire du bitcode.

## Pour toi
À ignorer sauf si tu écris un compilateur en Haskell : aucun usage courant en data ou MLOps.

