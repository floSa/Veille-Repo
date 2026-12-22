---
schema: 1
depot: SideStore/StosVPN
source_readme_sha: e5f90b1d64e9e5a4
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# SideStore/StosVPN

> **VPN local iOS qui sert SideStore et StikJIT pour activer le JIT hors ligne.**

## Le problème
Activer le JIT sur des apps installées hors App Store demande un tunnel réseau, souvent instable.

## Ce que ça fait vraiment
Crée un VPN local sur l'appareil via une extension de tunnel réseau. Une application SwiftUI le configure et le démarre ; l'extension traite les paquets. Le README annonce le mode hors ligne, sans détail.

## Comment c'est branché
```mermaid
flowchart TD
  SAP["StosVPNApp.swift"] --> CV["ContentView.swift"]
  CV --> PTP["PacketTunnelProvider.swift"]
  CV --> LOC["Localizable.strings"]
  PTP --> ENT["TunnelProv.entitlements"]
  PBX["project.pbxproj"] --> SAP
  PBX --> PTP
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Les extensions réseau iOS demandent des droits Apple particuliers (schéma simplifié d'après le code). Licence non identifiée.

## Ce que ce n'est pas
Ce n'est pas un VPN de confidentialité : rien ne dit qu'il sort de l'appareil. Documentation quasi absente.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : brique de sideloading iOS, sans usage data ni IA.

