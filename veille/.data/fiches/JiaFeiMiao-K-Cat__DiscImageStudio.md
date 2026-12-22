---
schema: 1
depot: JiaFeiMiao-K-Cat/DiscImageStudio
source_readme_sha: 48caae4d42caf0b1
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# JiaFeiMiao-K-Cat/DiscImageStudio

> **Logiciel qui grave une image visible sur la surface de CD, DVD ou Blu-ray.**

## Le problème
Dessiner sur la face d'un disque avec un graveur ordinaire demande de calculer les données selon la géométrie physique.

## Ce que ça fait vraiment
Convertit une image en ISO, RAW ou WAV+CUE pour CD, DVD et BD-R simple couche.
Offre aperçu, calibration à partir de photos et gravure directe expérimentale.
Interface WPF sous Windows, ligne de commande sous Linux et macOS.

## Comment c'est branché
```mermaid
flowchart TD
  design["DesignViewModel.cs"] --> cd["CdTrackGenerator.cs"]
  cli["Cli Program.cs"] --> cmd["UnifiedCommandRunner.cs"]
  cmd --> cd
  cmd --> br["BluRayImageMapping.cs"]
  cmd --> burn["WindowsImapiBurner.cs"]
  dvd["SolverEngine.cs"] --> enc["DvdEccBlockEncoder.cs"]
```

## Essayer
```bash
./disc-image-studio --help
./disc-image-studio cd-generate --input picture.png --output sample.wav --sectors 2
```

## Coût et pièges
Gratuit sous GPL-3.0 ou ultérieure ; il faut un graveur et des disques vierges sacrifiables.
La gravure directe est réservée à Windows.

## Ce que ce n'est pas
Pas un logiciel de gravure généraliste.
Le rendu dépend du disque et du graveur ; les CLI Linux et macOS sont expérimentales.

## Alternatives
arduinocelentano CDImage : le projet d'origine pour les images sur CD audio.

## Pour toi
À ignorer : curiosité technique de traitement de signal, sans usage professionnel.

