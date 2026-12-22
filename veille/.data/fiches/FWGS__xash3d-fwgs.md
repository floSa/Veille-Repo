---
schema: 1
depot: FWGS/xash3d-fwgs
source_readme_sha: 3110fbfa38663589
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# FWGS/xash3d-fwgs

> **Moteur de jeu multiplateforme** compatible Half-Life, pour joueurs et créateurs de mods.

## Le problème
Le moteur d'origine de Half-Life ne tourne pas sur toutes les plateformes ni architectures.

## Ce que ça fait vraiment
Fait tourner les données de Half-Life sur Windows, Linux, BSD, Android et iOS, x86 ou ARM.
Rendus OpenGL, GLES ou logiciel, serveur dédié, voix, IPv6.
Système de fichiers virtuel compatible GoldSrc.
Fork très modifié du Xash3D d'Unkle Mike.

## Comment c'est branché
Schéma simplifié d'après le diagramme du code.
```mermaid
flowchart TD
  APP["android/"] --> ENG["engine/"]
  ENG --> VFS["filesystem/"]
  ENG --> REF["ref/gl et ref/soft"]
  ENG --> PLAT["engine/platform/"]
  SRV["engine/server/"] --> VFS
  WAF["wscript"] --> ENG
```

## Essayer
```bash
git clone --recursive https://github.com/FWGS/xash3d-fwgs
./waf configure
./waf build
```

## Coût et pièges
Il faut le dossier `valve` d'un Half-Life acheté. Aucune licence détectée par GitHub.
En 64 bits, les jeux doivent être recompilés ; les builds tiers peuvent contenir des logiciels malveillants.

## Ce que ce n'est pas
Pas un jeu : aucune ressource fournie.
Ne pas utiliser les archives ZIP de GitHub, sans les dépendances.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : moteur de jeu rétro, sans apport pour un profil data.

