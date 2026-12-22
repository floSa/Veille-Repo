---
schema: 1
depot: acterglobal/a3
source_readme_sha: 1ab1d4a3abb884ea
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# acterglobal/a3

> **Application collaborative** sur Matrix, messagerie avec listes de tâches et discussions structurées.

## Le problème
Les messageries de groupe perdent tâches et discussions dans le fil.

## Ce que ça fait vraiment
Interface Flutter multiplateforme au-dessus d'un cœur Rust utilisant Matrix.
Le workspace Cargo compile `native/acter` sur `native/matrix`, exposé à Dart par `packages/rust_sdk`.
Ce rôle est déduit de l'arborescence, le README étant très court.

## Comment c'est branché
```mermaid
flowchart TD
  CARGO["Cargo.toml"] --> ACT["native/acter"]
  ACT --> MTX["native/matrix"]
  RSDK["packages/rust_sdk"] --> ACT
  LIB["app/lib"] --> RSDK
  CLI["native/cli"] --> ACT
  MAIN["main.dart"] --> LIB
```

## Essayer
Aucune commande documentée ; des versions nightly sont publiées dans les releases.

## Coût et pièges
Compiler demande Flutter et Rust. Il faut un serveur Matrix. Licence à vérifier.

## Ce que ce n'est pas
Ce n'est pas un serveur Matrix.
La documentation disponible est trop mince pour juger de la maturité.

## Alternatives
Aucune alternative nommée hormis la comparaison à WhatsApp.

## Pour toi
Ignorer : application sociale, et le README ne permet pas de l'évaluer.

