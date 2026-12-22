---
schema: 1
depot: PerformanC/ReZygisk
source_readme_sha: b99d27adcc3623f9
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# PerformanC/ReZygisk

> Implémentation libre de Zygisk pour appareils Android rootés avec KernelSU, APatch ou Magisk.

## Le problème
Les versions récentes de Zygisk Next ne sont plus ouvertes, donc impossibles à auditer alors qu'elles tournent en root.

## Ce que ça fait vraiment
Fork de Zygisk Next réécrit en C, qui fournit l'API Zygisk aux modules.
Un démon `zygiskd` et un injecteur chargent les modules dans les processus issus de Zygote.
Linker maison et interface web de gestion.

## Comment c'est branché
```mermaid
flowchart TD
  M3["service.sh"] --> Z1["zygiskd main.c"]
  Z1 --> Z2["zygiskd.c"]
  Z2 --> Z3["root_impl"]
  M3 --> L1["ptracer monitor.c"]
  L1 --> L2["injector entry.c"]
  W1["webroot"] -.-> Z2
```

## Essayer
Aucune commande documentée : flasher le zip `release` depuis le gestionnaire root, puis redémarrer.

## Coût et pièges
Gratuit, GPL-3.0. Demande un appareil rooté ; désactiver le Zygisk intégré de Magisk.

## Ce que ce n'est pas
Pas un outil de root en soi.
Un module root a accès à tout le système : le risque est réel.

## Alternatives
Zygisk Next est cité comme origine, à code désormais fermé, sans dépôt donné.

## Pour toi
À ignorer : modification de téléphone rooté, sans rapport avec ton métier.

