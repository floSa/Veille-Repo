---
schema: 1
depot: aleixrodriala/newtube
source_readme_sha: 2503767a882a7592
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# aleixrodriala/newtube

> **Client YouTube non officiel** pour téléphones Android, construit sur le moteur de SmartTube.

## Le problème
SmartTube vise la télévision, pas le téléphone.
L'application officielle n'offre pas tout en arrière-plan ni hors ligne sans abonnement.

## Ce que ça fait vraiment
Connexion au compte par code, lecture en arrière-plan, picture-in-picture et enregistrement hors ligne jusqu'en 1080p.
SponsorBlock, DeArrow et dislikes estimés sont intégrés ; pas de Shorts.
Lecture sur la TV via SmartTube ou Chromecast.

## Comment c'est branché
```mermaid
flowchart TD
  STV["smarttubetv/src"] --> COM["common/src"]
  STV --> SABR["sabr-media3"]
  STV --> DTP["doubletapplayerview-media3"]
  COM --> SABR
  NB["tools/netbench"] --> COM
  MB["macrobenchmark"] --> STV
```

## Essayer
```bash
apksigner verify --print-certs .apk
gh attestation verify .apk -R aleixrodriala/newtube
```

## Coût et pièges
Android 7.0 ou plus, installation hors Google Play.
YouTube peut refuser une vidéo ou un compte ; l'usage d'un client tiers est à tes risques.

## Ce que ce n'est pas
Ce n'est pas approuvé par le développeur de SmartTube.
Les builds ne sont pas encore reproductibles.

## Alternatives
- SmartTube : pour une Android TV.
- SmarterTube : autre portage de SmartTube pour téléphone, à comparer.
- NewPipe : sans connexion à un compte Google.

## Pour toi
À ignorer pour le travail : application personnelle de lecture vidéo, sans apport data.

