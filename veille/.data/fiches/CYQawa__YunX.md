---
schema: 1
depot: CYQawa/YunX
source_readme_sha: 351a392c6647ea86
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# CYQawa/YunX

> **Application Android** qui télécharge depuis des liens de disques cloud et de vidéos chinois.

## Le problème
Les services de partage chinois imposent leurs applications pour télécharger.

## Ce que ça fait vraiment
Reconnaît des liens Quark, Baidu, Xunlei, 115 et autres, et en extrait le code.
Analyse aussi des vidéos Douyin, Bilibili ou Pixiv.
Télécharge par segments avec reprise, jusqu'à 32 en parallèle.
Sauvegarde chiffrée des cookies et jetons.

## Comment c'est branché
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  AB --> SRC["app/src"]
  LIB["gopeed-classes.jar"] --> SRC
  PATCH["patch-gopeed-classes.py"] --> LIB
```

## Essayer
```bash
git clone https://github.com/CYQawa/YunX.git
```
Puis compiler avec Android Studio.

## Coût et pièges
Gratuit (AGPL-3.0). Connexion à tes comptes requise ; le README déconseille Baidu, qui peut restreindre le compte.

## Ce que ce n'est pas
Ce n'est pas un service officiel de ces plateformes.
Le README limite l'usage à l'étude, sans usage commercial.

## Alternatives
- YunX-Desktop : version PC officielle, maintenue par un collaborateur.

## Pour toi
Ignorer : visant des plateformes chinoises, avec risque pour les comptes et aucun apport métier.

