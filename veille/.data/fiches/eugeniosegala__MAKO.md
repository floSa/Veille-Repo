---
schema: 1
depot: eugeniosegala/MAKO
source_readme_sha: cd30cdf4f3b08f10
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# eugeniosegala/MAKO

> **Génération d'images, mise à l'échelle et shaders** pour les jeux sur SteamOS et Linux.

## Le problème
Sur Steam Deck ou sous Linux, certains jeux manquent de fluidité ou de netteté.

## Ce que ça fait vraiment
Une couche Vulkan génère des images intermédiaires, met à l'échelle et applique des shaders vkBasalt.
Un plugin Decky fournit les réglages par jeu ; le moteur s'installe aussi seul.
MAKO FG et MAKO Scaler sont les défauts ; les modèles Lossless Scaling sont optionnels et viennent de ta licence.

## Comment c'est branché
```mermaid
flowchart TD
  SRCP["src/index.tsx"] --> MPY["main.py"]
  MPY --> PYM["py_modules"]
  MPY --> REND["mako-render couche Vulkan"]
  REND --> BACK["mako-backend"]
  REND --> COM["mako-common"]
  EUI["mako-ui"] --> COM
```

## Essayer
Installer le ZIP via Decky, puis ajouter en option de lancement Steam :
```bash
/home/deck/.local/bin/mako-run %command%
```

## Coût et pièges
Testé surtout sur GPU AMD ; NVIDIA et Intel sont vérifiés par la communauté. Paquets x86_64 seulement.
Les résultats varient selon le jeu.

## Ce que ce n'est pas
Ce n'est pas une version officielle de Lossless Scaling, Decky ou vkBasalt.
Il ne distribue aucun fichier propriétaire. Le HDR est expérimental.

## Alternatives
Aucune proposée en remplacement ; lsfg-vk et vkBasalt sont les bases dont il dérive.

## Pour toi
À ignorer, car c'est un outil de confort de jeu, même si un modèle de génération d'images y figure.

