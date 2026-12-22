---
schema: 1
depot: securing/IOSSecuritySuite
source_readme_sha: c46c614110c33fbc
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: ignorer
---

# securing/IOSSecuritySuite

> **Bibliothèque Swift** de détection de jailbreak et de manipulation, pour développeurs d'applications iOS.

## Le problème
Une application sensible exécutée sur un appareil compromis peut être inspectée ou modifiée.

## Ce que ça fait vraiment
Détecte jailbreak, débogueur attaché, émulateur, outils de rétro-ingénierie, proxy et mode isolement.
Vérifie l'intégrité de l'application et, en expérimental, détecte les hooks.
Retourne un booléen ou la liste des contrôles en échec.

## Comment c'est branché
```mermaid
flowchart TD
  APP["FrameworkClientApp"] --> F["IOSSecuritySuite.swift"]
  F --> JB["JailbreakChecker"]
  F --> DB["DebuggerChecker"]
  F --> IC["IntegrityChecker"]
  F --> PX["ProxyChecker"]
  JB --> FC["FailedChecks.swift"]
```

## Essayer
Aucune commande shell documentée. Ajouter `pod 'IOSSecuritySuite'` au Podfile, puis :
```swift
if IOSSecuritySuite.amIJailbroken() { print("This device is jailbroken") }
```

## Coût et pièges
Gratuit jusqu'à 99 employés, 3 000 EUR par an de 100 à 1 000, 10 000 EUR au-delà. Déclarer les schémas d'URL dans `Info.plist`.

## Ce que ce n'est pas
Ce n'est pas une protection infaillible : la détection est locale et contournable, le README le dit.
Pas fait pour les Mac à puce Apple Silicon.

## Alternatives
Aucune nommée dans le README comme remplacement.

## Pour toi
À ignorer, car cela sert la sécurité d'applications iOS et la licence devient payante en grande entreprise.

