---
schema: 1
depot: ARMmbed/mbed-os
source_readme_sha: f234be1914e791fa
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# ARMmbed/mbed-os

> **Système embarqué** pour microcontrôleurs Cortex-M, pour développeurs d'objets connectés.

## Le problème
Écrire à nu RTOS, connectivité, stockage et pilotes pour chaque carte coûte cher.

## Ce que ça fait vraiment
Fournit threads, files d'événements, pilotes, piles réseau et BLE, systèmes de fichiers, au-dessus d'une couche matérielle et de ports par fabricant.

## Comment c'est branché
```mermaid
flowchart TD
  M["mbed.h"] --> R["rtos"]
  M --> D["drivers"]
  C["connectivity"] --> D
  S["storage"] --> D
  D --> H["hal"]
  H --> T["targets"]
  TO["tools"] --> T
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Arm a annoncé la fin de vie de Mbed. Une carte Cortex-M est nécessaire ; en production, surcharger les fonctions de sécurité comme `mbed_die`.

## Ce que ce n'est pas
Pas un projet à choisir pour un nouveau produit. Le dernier push date de 2024.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : plateforme en fin de vie, déconseillée même pour de l'IA embarquée.

