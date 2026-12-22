---
schema: 1
depot: yuliskov/SmartTube
source_readme_sha: b54da33f760e5c4c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# yuliskov/SmartTube

> **Client vidéo libre** pour téléviseurs Android, sans publicité et avec SponsorBlock.

## Le problème
L'application officielle sur téléviseur affiche des publicités et offre peu de réglages.

## Ce que ça fait vraiment
Navigation et lecture optimisées pour la télécommande, jusqu'en 8K et HDR selon le matériel.
Saut de segments SponsorBlock, vitesse réglable, chat en direct, image dans l'image.
Mise à jour intégrée.

## Comment c'est branché
```mermaid
flowchart TD
  M["MotherActivity.java"] --> V["ViewManager.java"]
  V --> B["BrowsePresenter.java"]
  B --> P["PlaybackPresenter.java"]
  P --> PM["PlayerManager.java"]
  PM --> E["ExoPlayerController.java"]
  P --> S["SponsorBlockController.java"]
```

## Essayer
```bash
git clone https://github.com/yuliskov/SmartTube.git
git submodule update --init
gradlew clean installStstableDebug
```

## Coût et pièges
Le README signale un poste de développement infecté, des versions possiblement touchées et des clés exposées : vérifier la version. Compilation avec OpenJDK 14 ou antérieur.

## Ce que ce n'est pas
Pas pour téléphone ni TV non Android. Client non officiel : YouTube peut le bloquer.

## Alternatives
Pour téléphone, le README cite LibreTube, NewPipe et ReVanced.

## Pour toi
Ignorer : usage de salon, sans intérêt professionnel.

