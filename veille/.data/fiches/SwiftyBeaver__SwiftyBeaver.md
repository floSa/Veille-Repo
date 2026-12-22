---
schema: 1
depot: SwiftyBeaver/SwiftyBeaver
source_readme_sha: e023daa0e0eaa617
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# SwiftyBeaver/SwiftyBeaver

> **Bibliothèque de journalisation** Swift avec plusieurs destinations, pour applications Apple et serveurs Swift.

## Le problème
Les `print` épars donnent des journaux sans niveaux, sans couleurs ni fichier.
Diagnostiquer une application ou un serveur devient pénible.

## Ce que ça fait vraiment
Offre cinq niveaux de log, des formats personnalisables, dont JSON, et un contexte par message.
Écrit vers la console Xcode (OSLog ou print), un fichier ou Google Cloud ; on peut créer ses destinations.
Des filtres s'appliquent par destination.

## Comment c'est branché
```mermaid
flowchart TD
  A["SwiftyBeaver.swift"] --> B["BaseDestination.swift"]
  B --> E["ConsoleDestination.swift"]
  B --> F["FileDestination.swift"]
  B --> G["GoogleCloudDestination.swift"]
  B --> C["Filter.swift"]
```

## Essayer
```bash
docker run --rm -it -v $PWD:/app swiftybeaver /bin/bash -c "cd /app ; swift build ; swift test"
```
Installation par Swift Package Manager, CocoaPods ou Carthage.

## Coût et pièges
Gratuit, MIT. Swift Package Manager ne prend en charge que Swift 4 et 5.
Dernier push en novembre 2024.

## Ce que ce n'est pas
Pas une plateforme d'observabilité : ni métriques ni traces.
Inutilisable hors de Swift.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : réservé au développement Swift, sans emploi dans une pile data ou Python.

