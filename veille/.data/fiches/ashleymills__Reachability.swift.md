---
schema: 1
depot: ashleymills/Reachability.swift
source_readme_sha: aafaffa749f0e977
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# ashleymills/Reachability.swift

> **Bibliothèque Swift qui signale les changements de connectivité réseau sur les plateformes Apple.**

## Le problème
Une appli Apple doit savoir si elle est en Wi-Fi, en cellulaire ou hors ligne, et l'exemple d'Apple est peu pratique en Swift.

## Ce que ça fait vraiment
Réécrit l'exemple Reachability d'Apple en Swift.
Notifie par closures ou par `NotificationCenter`, sur la file principale.
Couvre iOS, macOS et tvOS ; toute la logique tient dans un seul fichier.

## Comment c'est branché
```mermaid
flowchart TD
  spm["Package.swift"] --> reach["Reachability.swift"]
  pod["ReachabilitySwift.podspec"] --> reach
  priv["PrivacyInfo.xcprivacy"] --> reach
  ios["ReachabilitySample iOS"] --> reach
  tst["ReachabilityTests.swift"] --> reach
```

## Essayer
```bash
brew update
brew install carthage
carthage update
```
Autres voies : `pod 'ReachabilitySwift'` avec CocoaPods, Swift Package Manager, ou copie du fichier.

## Coût et pièges
Gratuit sous MIT.
La compatibilité annoncée s'arrête à iOS 12, macOS 10.14 et tvOS 12 ; le dernier push date d'octobre 2024.

## Ce que ce n'est pas
Pas un client réseau ni un test de joignabilité applicatif : il suit l'état de la connexion.

## Alternatives
tonymillion/Reachability : le projet dont celui-ci s'inspire.

## Pour toi
À ignorer : utile uniquement à une appli Apple, sans rapport avec un travail data ou IA.

