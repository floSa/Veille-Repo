---
schema: 1
depot: rust-lang/libc
source_readme_sha: 5af805465cb8cfa4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# rust-lang/libc

> **Liaisons FFI brutes** vers les bibliothèques système, pour les développeurs Rust proches de l'OS.

## Le problème
Appeler une fonction C depuis Rust demande les types, constantes et signatures exacts de chaque plateforme.
Les recopier à la main est source d'erreurs.

## Ce que ça fait vraiment
Le crate expose à sa racine les types, constantes et fonctions de la plateforme de compilation.
`src/lib.rs` aiguille vers le module cible.
`ctest` génère des tests C que `libc-test` exécute en CI contre les vrais en-têtes.
Les API Windows n'y sont pas.

## Comment c'est branché
```mermaid
flowchart TD
  C["Cargo.toml et build.rs"] --> L["src/lib.rs"]
  L --> U["src/unix"]
  L --> N["src/new"]
  L --> F["src/fuchsia"]
  G["ctest/src"] --> T["libc-test/tests"]
  T --> L
```

## Essayer
Le README ne donne pas de commande, seulement la dépendance à ajouter dans `Cargo.toml` :
```bash
libc = "0.2"
```

## Coût et pièges
Gratuit ; le code appelant reste `unsafe` et dépend de la plateforme.
Le besoin réel est une chaîne d'outils Rust.

## Ce que ce n'est pas
Ce n'est pas une enveloppe sûre autour du système.
Pour Windows, le README renvoie à `windows-sys`.

## Alternatives
- `windows-sys` : pour les liaisons Windows, absentes ici.

## Pour toi
À ignorer : tu le tireras en dépendance indirecte si tu compiles du Rust, sans jamais avoir à le choisir.

