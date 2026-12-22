---
schema: 1
depot: qaul/qaul.net
source_readme_sha: 9dc0931a7f556967
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: surveiller
---

# qaul/qaul.net

> **Messagerie maillée** fonctionnant sans Internet, de proche en proche entre appareils.

## Le problème
Sans réseau (panne, catastrophe, coupure), les messageries habituelles ne marchent plus.

## Ce que ça fait vraiment
D'après le code : un cœur Rust, libqaul, gère le pair à pair via libp2p et le Bluetooth ; une interface Flutter et un module iOS dialoguent avec lui par messages protobuf. Le README ne détaille rien.

## Comment c'est branché
```mermaid
flowchart TD
  UI["qaul_ui - Flutter"] --> GEN["protobuf/generated"]
  GEN --> LIB["rust/libqaul"]
  LIB --> P2P["libp2p_modules"]
  LIB --> BLE["ble_module"]
  CLI["rust/clients"] --> LIB
  SIM["qaul-sim"] --> LIB
```

## Essayer
Aucune commande documentée ; le README renvoie à la documentation.

## Coût et pièges
Gratuit, AGPL-3.0. La portée dépend de la densité d'appareils à proximité. 131 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas un VPN ni un accès à Internet. Garanties de sécurité et plateformes prises en charge ne sont pas décrites dans le README.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller par curiosité pour le pair à pair en Rust ; aucun usage data direct.

