---
schema: 1
depot: alvr-org/ALVR
source_readme_sha: 2d458ca13c2c3636
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# alvr-org/ALVR

> **Diffusion en Wi-Fi des jeux SteamVR du PC vers un casque autonome.**

## Le problème
Jouer à des titres PC en réalité virtuelle avec un casque autonome impose sinon un câble.

## Ce que ça fait vraiment
Le serveur sur PC capture et encode les images de SteamVR, les envoie par le réseau au client OpenXR du casque, qui décode et renvoie le suivi des mouvements. Un tableau de bord et un lanceur pilotent le tout.

## Comment c'est branché
```mermaid
flowchart TD
  cxr["client_openxr"] --> core["client_core"]
  core --> sock["sockets/udp.rs"]
  sock --> srv["server_core"]
  srv --> drv["server_openvr"]
  drv --> enc["EncodePipeline.cpp"]
  dash["dashboard"] --> srv
```

## Essayer
Aucune commande documentée : suivre le guide d'installation ou télécharger le lanceur.

## Coût et pièges
Casque compatible, SteamVR, PC de jeu avec GPU NVIDIA, AMD ou Intel récent et Wi-Fi 5 GHz. macOS non pris en charge.

## Ce que ce n'est pas
Pas un lecteur autonome : sans PC puissant, rien ne fonctionne. Pas tous les casques.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : réalité virtuelle de loisir, sans lien avec la data ou l'IA.

