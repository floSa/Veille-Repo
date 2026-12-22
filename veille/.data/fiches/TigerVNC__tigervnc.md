---
schema: 1
depot: TigerVNC/tigervnc
source_readme_sha: 15ffb7deece72a55
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# TigerVNC/tigervnc

> **Serveurs et clients VNC pour piloter à distance un bureau Unix ou Windows.**

## Le problème
Utiliser une application graphique sur une machine distante demande un affichage déporté fluide.

## Ce que ça fait vraiment
Fournit le visualiseur `vncviewer` et des serveurs : `Xvnc`, `x0vncserver`, `w0vncserver` (Wayland), `winvnc`.
Tous partagent la bibliothèque du protocole RFB.
L'encodage Tight est accéléré par libjpeg-turbo.

## Comment c'est branché
```mermaid
flowchart TD
  I["vncviewer"] --> A["common/rfb"]
  E["unix/xserver Xvnc"] --> A
  G["w0vncserver"] --> A
  A --> B["common/rdr"]
  A --> C["common/network"]
  K["CMakeLists.txt"] --> E
```

## Essayer
Aucune commande documentée dans le README, hormis le service `vncserver@.service`.

## Coût et pièges
Gratuit sous GPL-2.0. Il faut définir un mot de passe avec `vncpasswd` avant l'authentification VNC.
`winvnc` n'est plus maintenu.

## Ce que ce n'est pas
`x0vncserver` est jugé inefficace par le projet lui-même.
La sécurisation du réseau reste à ta charge.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Utile pour obtenir un bureau graphique sur un serveur de calcul quand le notebook ne suffit pas.

