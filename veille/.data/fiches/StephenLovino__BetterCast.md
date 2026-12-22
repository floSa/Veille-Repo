---
schema: 1
depot: StephenLovino/BetterCast
source_readme_sha: f23cdf7f3487f14a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# StephenLovino/BetterCast

> **Écran supplémentaire sans fil** pour Mac ou PC, sur presque tout appareil.

## Le problème
Les solutions d'extension d'écran sont souvent limitées à une marque, payantes ou liées à un matériel.

## Ce que ça fait vraiment
Le Mac crée un écran virtuel, le capture, l'encode en H.264 et l'envoie en TCP.
Les récepteurs iOS, Android, Windows et Linux décodent et renvoient souris et clavier.
Audio AAC optionnel et plusieurs appareils à la fois ; l'émetteur Windows est en bêta.

## Comment c'est branché
```mermaid
flowchart TD
  A["VirtualDisplayManager.swift"] --> B["ScreenRecorder.swift"]
  B --> C["VideoEncoder.swift"]
  C --> D["VideoDecoder.swift"]
  C --> E["TcpClient.kt"]
  C --> F["NetworkListener.cpp"]
  G["ServiceDiscovery.kt"] --> E
  E --> H["InputHandler.swift"]
```

## Essayer
```bash
chmod +x BetterCast*.AppImage
```
Aucune autre commande documentée : binaires sur bettercast.online.

## Coût et pièges
Hors Apple à Apple, les deux appareils doivent partager le même réseau. Permissions d'écran et d'accessibilité sur Mac.
Récepteur iOS pas encore disponible dans l'UE.

## Ce que ce n'est pas
Ce n'est pas garanti : le README précise une utilisation à vos risques.

## Alternatives
- OpenDisplay : solution open source si tout est chez Apple.
- spacedesk : Windows vers mobile.

## Pour toi
À ignorer pour la veille métier, sauf besoin d'un second écran bon marché.

