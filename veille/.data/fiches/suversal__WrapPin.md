---
schema: 1
depot: suversal/WrapPin
source_readme_sha: c9dad19c0f2a068b
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales, mainteneur unique]
verdict: ignorer
---

# suversal/WrapPin

> Application iOS en chinois qui simule la position de l'iPhone, pour développement et tests.

## Le problème
Tester une application géolocalisée demande de se déplacer, ou de garder un Mac avec Xcode branché pour simuler la position.

## Ce que ça fait vraiment
Elle règle une position fixe, ou simule marche et conduite sur un itinéraire Apple Plans, via le service de simulation de localisation des outils développeur d'Apple. Appairage et tunnel local passent par un moteur Rust. C'est un fork communautaire de Roam Control, avec interface en chinois simplifié.

## Comment c'est branché
```mermaid
flowchart TD
  WA["WrapPinApp.swift"] --> AM["AppModel.swift"]
  AM --> HV["HomeView.swift"]
  AM --> PS["PairingService.swift"]
  PS --> FFI["WrapPinPairingFFI/src/lib.rs"]
  AM --> LDS["LocalDeviceSessionCoordinator.swift"]
  LDS --> BTM["BuiltInTunnelManager.swift"]
  BTM --> PTP["PacketTunnelProvider.swift"]
```

## Essayer
```bash
shasum -a 256 文件名.ipa
```
Seule commande du README (vérification de l'IPA, `文件名` = nom du fichier). L'installation passe par iLoader, SideStore et LocalDevVPN.

## Coût et pièges
Compte Apple gratuit suffisant mais signature à renouveler tous les sept jours ; iOS 18 minimum, mode développeur et appairage requis. La licence PolyForm Noncommercial interdit l'usage commercial. Plusieurs scénarios restent à valider sur matériel réel.

## Ce que ce n'est pas
Ni un VPN ni un changement d'adresse IP, et pas la version officielle de l'amont. Certaines applications vérifient d'autres signaux. À réserver à ses propres appareils.

## Alternatives
- bennix/WLOC : réécrit la localisation réseau par proxy, sans passer par le mode développeur.
- Yu9191/wloc : autre variante de la même approche.

## Pour toi
À ignorer pour un profil data et MLOps : outil de test mobile de niche, non commercial, avec un montage de sideload lourd.

