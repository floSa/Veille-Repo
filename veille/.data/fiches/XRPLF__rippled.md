---
schema: 1
depot: XRPLF/rippled
source_readme_sha: fbc2c7d89e298215
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# XRPLF/rippled

> **Serveur du XRP Ledger**, registre distribué avec consensus tolérant aux fautes byzantines.

## Le problème
Régler des transactions sans opérateur central suppose un réseau de nœuds qui s'accordent.

## Ce que ça fait vraiment
`xrpld` participe au réseau, valide et enregistre les transactions, avec plusieurs modes selon la configuration.
Fonctions intégrées : séquestre, canaux de paiement, place d'échange décentralisée.
Écrit surtout en C++.

## Comment c'est branché
```mermaid
flowchart TD
  srv["src/xrpld"] --> lib["src/libxrpl"]
  lib --> inc["include/xrpl"]
  test["src/test"] --> srv
  cmake["CMakeLists.txt"] --> conan["conanfile.py"]
  srv --> pkg["package"]
  pkg --> cfg["cfg/xrpld-example.cfg"]
```

## Essayer
Aucune commande documentée dans le README : voir `BUILD.md`.

## Coût et pièges
Logiciel gratuit sous ISC ; faire tourner un nœud coûte en machine et en maintenance.

## Ce que ce n'est pas
Ce n'est pas un portefeuille ni un serveur d'API : le README oriente vers Clio pour ce dernier.
Les chiffres de débit annoncés sont ceux du projet.

## Alternatives
Clio : serveur d'API et d'historique complet pour le même registre.

## Pour toi
À ignorer : infrastructure de cryptoactif, hors périmètre data et IA.

