---
schema: 1
depot: microsoft/MIDI
source_readme_sha: f8d5b28cb2a31f39
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# microsoft/MIDI

> **Pile MIDI 1.0 et 2.0** officielle de Windows, pour développeurs d'applications musicales.

## Le problème
L'ancien support MIDI de Windows ignore MIDI 2.0 et traîne des limites et des bogues.

## Ce que ça fait vraiment
Nouveau service et API, pilote USB MIDI 2.0 donné par l'AMEI, nouveaux transports et outils. Exemples C++, C# et PowerShell, traçage pour le diagnostic.

## Comment c'est branché
```mermaid
flowchart TD
  INST["src/installers"] --> IN["src/in-box"]
  IN --> PL["src/service-plugins"]
  CPP["samples/cpp-winrt"] --> IN
  CS["samples/csharp-net"] --> IN
  DIAG["diagnostics/trace-logging"] --> IN
  DOC["docs/sdk-reference"] --> IN
```

## Essayer
Aucune commande documentée ; voir la page des releases et `aka.ms/midi`.

## Coût et pièges
Gratuit, sous MIT. Spécifique à Windows ; l'installation et les versions requises sont dans la documentation externe.

## Ce que ce n'est pas
Ce n'est pas un logiciel musical, ni un projet de la MIDI Association.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : API audio système sans usage en data ou IA, hors projet musical.

