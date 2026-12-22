---
schema: 1
depot: NordicSemiconductor/IOS-nRF-Connect-Device-Manager
source_readme_sha: 2ce7385b08da85c9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# NordicSemiconductor/IOS-nRF-Connect-Device-Manager

> **Bibliothèque Swift pour mettre à jour le firmware d'appareils embarqués en Bluetooth LE.**

## Le problème
Mettre à jour à distance des microcontrôleurs demande d'implémenter le protocole SMP et ses modes.

## Ce que ça fait vraiment
Implémente McuManager et SUIT : envoi d'images, test, reset, confirmation, fichiers, statistiques et journaux.
`iOSOtaLibrary` récupère les paquets via nRF Cloud.

## Comment c'est branché
```mermaid
flowchart TD
  P["Package.swift"] --> M["McuManager.swift"]
  P --> O["iOSOtaLibrary/Source"]
  S["podspec"] --> M
  E["Example AppDelegate.swift"] --> M
  E --> O
  O --> M
```

## Essayer
Aucune commande shell documentée : ajouter l'URL via SPM, ou `pod 'iOSMcuManagerLibrary'`.

## Coût et pièges
Gratuit (Apache-2.0). Le mode par défaut `.confirmOnly` ne récupère pas d'un démarrage raté.
Appels depuis le fil principal ; SUIT limité à SHA256.

## Ce que ce n'est pas
Ce n'est pas l'ancienne bibliothèque NordicDFU.
Pas utilisable sans appareil compatible SMP.

## Alternatives
Aucune retenue : le README cite l'ancienne bibliothèque McuManager, plus maintenue.

## Pour toi
Ignorer : firmware mobile et IoT, sauf projet embarqué avec capteurs Nordic.

