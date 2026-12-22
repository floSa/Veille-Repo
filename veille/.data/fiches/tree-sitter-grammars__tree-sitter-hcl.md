---
schema: 1
depot: tree-sitter-grammars/tree-sitter-hcl
source_readme_sha: acb8c5e13e1aa28e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# tree-sitter-grammars/tree-sitter-hcl

> **Grammaire tree-sitter** pour HCL et Terraform, pour éditeurs et outils d'analyse.

## Le problème
Analyser des fichiers Terraform de façon incrémentale demande un vrai parseur.

## Ce que ça fait vraiment
Compile la grammaire, avec un dialecte Terraform, en parseur C complété d'un scanner.
Expose des liaisons Rust, Node, Go, Python et C.
Le README rapporte 1892 fichiers réels analysés sans échec.

## Comment c'est branché
```mermaid
flowchart TD
  MK["make_grammar.js"] --> GJS["grammar.js"]
  GJS --> PC["src/parser.c"]
  SC["src/scanner.c"] --> PC
  PC --> PY["bindings/python"]
  PC --> GO["bindings/go"]
  COR["test/corpus"] --> GJS
```

## Essayer
```bash
nix-shell --run 'tree-sitter test'
```

## Coût et pièges
Gratuit ; Nix recommandé pour développer.
Le taux de succès porte sur le corpus du dépôt, pas sur tout fichier possible.

## Ce que ce n'est pas
Pas un validateur Terraform : aucune vérification sémantique.
Pas un formateur.

## Alternatives
Aucune citée dans le README.

## Pour toi
Surveiller : utile pour découper du code Terraform dans un RAG ou un contrôle d'infrastructure.

