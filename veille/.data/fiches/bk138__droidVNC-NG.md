---
schema: 1
depot: bk138/droidVNC-NG
source_readme_sha: 750b245b6ef9ca7f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# bk138/droidVNC-NG

> **Serveur VNC** pour Android sans root, pour piloter un appareil à distance.

## Le problème
Contrôler un téléphone ou une tablette à distance exige souvent un accès root ou un service tiers.

## Ce que ça fait vraiment
Partage l'écran et accepte souris et clavier via le service d'accessibilité, sur Android 7 ou plus.
Client web noVNC intégré, connexion inverse, répéteur, transfert de fichiers, démarrage automatique.
Pilotable par Intents et préconfigurable par fichier JSON ou MDM.

## Comment c'est branché
```mermaid
flowchart TD
  BG["build.gradle"] --> AB["app/build.gradle"]
  AB --> AS["app/src"]
  JPG["libjpeg-turbo"] --> VNC["libvncserver"]
  VNC --> AS
  NOVNC["noVNC"] --> AS
  INT["Intent-Interface.md"] --> AS
```

## Essayer
```bash
git submodule update --init
adb shell cmd appops set net.christianbeier.droidvnc_ng PROJECT_MEDIA allow
```
Installation courante : F-Droid ou Google Play.

## Coût et pièges
Gratuit, GPL-2.0. Depuis Internet, seul l'échange du mot de passe est chiffré : passer par un VPN.
Depuis Android 10, l'autorisation de capture est redemandée à chaque démarrage.

## Ce que ce n'est pas
Pas un accès à distance chiffré de bout en bout. Pas d'écrans secondaires ; certaines applications Android 16 ignorent les entrées.

## Alternatives
- oNaiPs/droid-VNC-server : l'ancêtre cité, seulement pour comprendre l'origine.

## Pour toi
À garder pour automatiser ou démontrer une application mobile sur un appareil de test, dans un réseau de confiance.

