---
schema: 1
depot: openthread/openthread
source_readme_sha: 4486240462a52785
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# openthread/openthread

> Implémentation ouverte du protocole réseau Thread, publiée par Google, pour objets connectés.

## Le problème
Développer un produit maison connectée demande une pile réseau Thread certifiée et portable.

## Ce que ça fait vraiment
Couvre les couches Thread (IPv6, 6LoWPAN, 802.15.4, maillage) et le Border Router, spécification 1.4.0.
Architectures SoC ou coprocesseur réseau, avec une abstraction matérielle étroite.
Tests nexus, toranj et unitaires ; CMake ou GN.

## Comment c'est branché
```mermaid
flowchart TD
  CL["src/cli"] --> IN["include/openthread"]
  IN --> CO["src/core"]
  NC["src/ncp"] --> CO
  PX["src/posix"] --> NC
  PL["examples/platforms"] --> CO
  TP["third_party"] --> CO
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à openthread.io.

## Coût et pièges
Gratuit, BSD-3-Clause. Matériel 802.15.4 nécessaire pour un réseau réel ; la certification produit est à part.

## Ce que ce n'est pas
Pas une application domotique.
Pas un protocole applicatif : Thread ne s'occupe que du réseau.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : embarqué IoT, loin de la data sauf projet matériel.

