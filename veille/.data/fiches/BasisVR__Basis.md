---
schema: 1
depot: BasisVR/Basis
source_readme_sha: 094240bc9ce132a2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# BasisVR/Basis

> **Framework Unity pour créer des jeux VR sociaux et en réseau.**

## Le problème
Monter le réseau, la voix, les avatars et le support de plusieurs casques d'un monde VR partagé prend des mois.
Les plateformes fermées limitent les modifications.

## Ce que ça fait vraiment
Fournit des paquets client Unity 6 et un serveur .NET partageant le protocole réseau.
Prend en charge OpenXR et SteamVR, dont Quest, et une version navigateur WebGPU.
Le README précise qu'aucune IA générative n'est embarquée, seulement de petits modèles locaux.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["Basis/Packages"] --> NC["BasisNetworkCore"]
  NC --> NS["BasisNetworkServer"]
  CB["Contrib - auth et crypto"] --> NS
  ST["BasisServerTests"] --> NS
  GT["Tools/GpuTests"] --> PKG
```

## Essayer
```bash
git clone https://github.com/BasisVR/Basis.git
```
Ouvrir avec Unity, charger la scène `Initialisation` et lancer.

## Coût et pièges
Demande Unity 6 ; la version web exige WebGPU et Memory64, sans voix ni VR.
Le transport WebSocket est un paquet séparé ; le README annonce MIT mais GitHub n'identifie pas la licence.

## Ce que ce n'est pas
Pas un monde social prêt à l'emploi.
Des composants tiers ont leurs propres licences et marques.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : le développement VR sous Unity est hors de ton périmètre.

