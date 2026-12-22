---
schema: 1
depot: migueldeicaza/SwiftTerm
source_readme_sha: 437669925808b702
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# migueldeicaza/SwiftTerm

> **Bibliothèque d'émulation de terminal** VT100/Xterm en Swift, à embarquer dans des applications Apple.

## Le problème
Écrire un émulateur de terminal correct (Unicode, graphismes, BiDi, séquences) est long et plein de cas limites.

## Ce que ça fait vraiment
Un moteur indépendant de l'interface, avec vues AppKit et UIKit, rendu Metal facultatif, images Sixel, iTerm2 et Kitty, recherche et sélection.
Un coeur Embedded Swift et une version WebAssembly existent, ainsi qu'un outil `termcast` pour enregistrer des sessions.

## Comment c'est branché
```mermaid
flowchart TD
  LP["LocalProcess.swift"] --> TM["Terminal.swift"]
  TM --> EP["EscapeSequenceParser.swift"]
  TM --> BF["Buffer.swift"]
  MV["MacTerminalView.swift"] --> TM
  IV["iOSTerminalView.swift"] --> TM
  WE["Exports.swift wasm"] --> TM
```

## Essayer
```bash
swift build
swift test
swift run termcast record output.cast
swift run termcast playback my-session.cast
```

## Coût et pièges
Gratuit (MIT). Le README décrit l'API 2.0 ; la 1.x vit sur la branche `v1.x`.
Embedded Swift demande Swift 6.2, et SSH n'est pas fourni par le coeur.

## Ce que ce n'est pas
Ce n'est pas une application terminal : c'est le moteur et les vues.
La connexion SSH reste à assembler, comme dans l'exemple iOS.

## Alternatives
Non documenté : le README cite xterm.js et XtermSharp comme origines, pas comme options.

## Pour toi
À ignorer sauf développement d'une application Apple ou web avec terminal intégré, car il ne sert pas directement un flux data ou IA.

