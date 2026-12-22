---
schema: 1
depot: fzyzcjy/flutter_rust_bridge
source_readme_sha: 519b502b8a34cdb6
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# fzyzcjy/flutter_rust_bridge

> **Générateur de liaisons** entre Dart/Flutter et Rust, pour développeurs d'applications multiplateformes.

## Le problème
Appeler du Rust depuis Flutter oblige à écrire à la main du code de liaison répétitif et source d'erreurs mémoire.

## Ce que ça fait vraiment
On écrit du Rust normal, `flutter_rust_bridge_codegen` génère les glues Dart et Rust.
Types arbitraires, async et sync, appels de Rust vers Dart, `Stream` et `Result` traduits.
Cibles : Android, iOS, Windows, Linux, macOS et Web. Le parsing de crates tierces reste expérimental.

## Comment c'est branché
```mermaid
flowchart TD
  gen["frb_codegen/src"] --> rt["frb_rust/src"]
  gen --> dart["frb_dart/lib"]
  mac["frb_macros/src"] --> rt
  rt --> ex["frb_example/pure_dart"]
  dart --> ex
  tools["tools/frb_internal"] --> ex
```

## Essayer
```bash
cargo install flutter_rust_bridge_codegen && flutter_rust_bridge_codegen create my_app && cd my_app && flutter run
flutter_rust_bridge_codegen generate && flutter run
```

## Coût et pièges
Gratuit, licence MIT. Il faut les chaînes d'outils Rust et Flutter installées.

## Ce que ce n'est pas
Ce n'est pas un framework d'interface : Flutter fait l'interface, le pont ne fait que la liaison.
Certaines fonctions (lifetimes, crates tierces) sont annoncées expérimentales.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu dois embarquer un calcul Rust dans une application mobile, ce qui sort du quotidien data et MLOps.

